# Tricks
To run something in the terminal without it outputting log messages and keep it separate from the app:
```bash
app >/dev/null 2>&1 & disown
```
# Manually Reading USBs
To read USBs on Arch, there are many applications that help do this. When your archlinux install is barebones, there is a way to do it manually:

First, find the usb (and its partition(s)) using lsblk:
```bash
lsblk -f
```
If it's not made already, make a usb directory in your mount directory (as we will mount the partition into that directory). You can do this step anyway if you're unsure:
```bash
sudo mkdir -p /mnt/usb
```
Now mount the usb (using the partition identifier name) onto the directory (in my case, my usb (really the usb's partition name) is named sdb1) and grant necessary permissions to write onto the usb for the user:
```bash
# -o - options, gid = users - the group ownership of files on the mounted filesystem, fmask=113,dmask=002 - setting specific permissions to the group, /dev/sdb1 - usb partition id, /mnt/usb - directory being mounted onto.
mount -o gid=users,fmask=113,dmask=002 /dev/sdb1 /mnt/usb
```
You can access the contents of the usb in the directory /mnt/usb now. You can check its contents by:
```bash
ls /mnt/usb
```
When you are done, you need to unmount the drive before removing the usb:
```bash
sudo umount /mnt/usb
```
# File management
To 'cut and paste' (move a file):
```bash
mv path/to/file destination/folder
```
The same command can also be used to rename a directory
```bash
mv old/name/of/directory new/name/of/directory
```
To remove a file:
```bash
rm filename
```
# Configuring hibernation
When putting the laptop to sleep, the session is frozen on your ram and the laptop goes into a low power mode. For hibernation, the session stored on your ram is saved onto your disk and the laptop is completely powered off. In order to be able to hibernate the laptop, there must be somewhere on the disk that can accommodate for the hibernation image. This is usually the swap partition, but ours is 4gb. It is too much to manually change the partitions to make the swap partition bigger so instead we will create a 'swap' file on the root partition that will store our hibernation image. Since our ram is 32gb, typically you would want a 32gb swap file on root, but since we will likely never have such high ram usage, I will opt for a 24gb swap file on root. My root partition as is, is 60gb with 15gb currently being used:
```bash
df -h /
```
Even though my /home directory is sufficiently large to host a 32gb swap file, the /home directory would need access to things deep into the system which we can grant but would cause a security risk if compromised. 

First we create the swap file:
```bash
# creates a file called /swapfile in the root directory, reserving 24gb.
sudo fallocate -l 24G /swapfile
# restricts access to the file to the root and restricts reading or modifying the swap file.
sudo chmod 600 /swapfile
# formats the file into a swap-space format.
sudo mkswap /swapfile
# activates swap file.
sudo swapon /swapfile
```
We can see the swap file now in the system:
```bash
swapon --show
```
We need it to activate automatically on boot:
```bash
# edit config file that tell the system what file systems and swap spaces to mount or enable on startup.
sudo nvim /etc/fstab
# none - no mount point needed, swap - identifies it as a swap space, defaults - uses defaults mount/activation options, 0 - excludes it from the dump backup utility, 0 - disables file system checking (fsck)
# In nvim, add: /swapfile none swap defaults 0 0
```
Now the /swapfile is enabled every time on startup.

Now run the following commands:
```bash
# findmnt - displays mounted filesystems, -n - hides column headings, -o - displays only the file system UUID, -T /swapfile - finds which file system contains /swapfile.
# finds the file system partition where the swap file is stored
findmnt -no UUID -T /swapfile.
# filefrage - examines file fragmentation, -v - displays detailed information, /swapfile - the file being examined.
# displays file fragmentation and disk regions occupied by the file. 
sudo filefrag -v /swapfile
# grep - searches for matching text, '^HOOKS=' - matches lines beginning with HOOKS=, /etc/mkinitcpio.conf - config file for generating the initial ram file system.
# checks which components of Linux loads during early boot.
grep '^HOOKS=' /etc/mkinitcpio.conf
# displays the default kernel boot parameters configured in GRUB. Will need certain parameters for swap-file hibernation.
grep '^GRUB_CMDLINE_LINUX_DEFAULT=' /etc/default/grub
# stat - displays file system information, -f - displays file system details rather than file details, -c - formats the output, %S - reports the fundamental block size.
# displays file system's block size. Necessary for calculation 'swap-file offsets'.
stat -f -c 'Filesystem block size: %S' /
# displays 'memory page size' used by the operating system.
getconf PAGESIZE
# displays currently active swap devices and files.
swapon --show
```
We use the output of that to then configure GRUB correctly. The output of 
```bash
findmnt -no UUID -T /swapfile
```
gives the file system partition containing /swapfile. In our GRUB configuration, we will then amend with the output (later):
```
resume= 'output'
```
so Linux knows which file system partition will contain our hibernation image. Then we specify the physical location by the physical offset of extent 0 in 
```bash
sudo filefrag -v /swapfile
```
The block and memory page sizes we have (4096 bytes) makes calculating the physical offset for 'resume' straightforward (that will go in GRUB). We just use the exact physical offset of extent 0. We then amend GRUB again with the following:
```bash
resume_offset= 'physical offset of extent 0'
```
Finally, to do the update of the GRUB configuration:
```bash
sudo nvim /etc/default/grub
# In nvim: Change GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet" to GRUB_CMDLINE_LINUX_DEFAULT="loglevel=3 quiet resume=UUID= partition with /swapfile resume_offset= physical offset of extent 0"
```
Then we do some refreshes:
```bash
# regenerates GRUB and initramfs (ram file system for completeness).
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo mkinitcpio -P
```
Then reboot. Do some checks to see everything went fine:
```bash
# displays the resume and resume_offset parameters.
cat /proc/cmdline
# displays the device identifier (major:minor device number identifying a block device) that the Linux kernel is configured to use when resuming from hibernation. The following should correspond (in the second number of the output) to the partition where /swapfile is (where the root partition is).
cat /sys/power/resume
# checks the resume_offset paramter (again).
cat /sys/power/resume_offset
```
You can test hibernation:
```bash
systemctl hibernate
```
If it fails, check:
```bash
journalctl -b -u systemd-hibernate.service
```
We want the laptop to then suspend-then-hibernate when we close the lid. We also want the time between sleeping to hibernating to be 30 mins. This is fairly straightfoward.

We use systemd to configure this. logind handles lid events:
```bash
# creates a directory for the config for lid events.
sudo mkdir -p /etc/systemd/logind.conf.d
sudo nvim /etc/systemd/logind.conf.d/lid.conf
# In nvim: [Login]
# HandleLidSwitch=suspend-then-hibernate
# HandleLidSwitchExternalPower=suspend-then-hibernate
# HandleLidSwitchDocked=suspend-then-hibernate
```
Then, we change the time it takes for sleep to transition to hibernation:
```bash
# creates a directory for sleep configuration
sudo mkdir -p /etc/systemd/sleep.conf.d
sudo nvim /etc/systemd/sleep.conf.d/hibernate.conf
# In nvim: [Sleep]
# HibernateDelaySec=45min
sudo reboot
# checks that systemd recognises the mode. It should display Loaded: loaded.
systemctl status systemd-suspend-then-hibernate.service
```
# Connecting to UniWireless
The instructions for connecting to UniWireless on a Linux machine are here: https://www.unimelb.edu.au/wireless/uniwireless. However, these need to be manually inputed using nmcli. Based on those instructions, we have to do the following:
```bash
nmcli connection add type wifi con-name UniWireless ifname "*" ssid UniWireless
nmcli connection modify UniWireless wifi-sec.key-mgmt wpa-eap 802-1x.eap peap 802-1x.phase2-auth mschapv2 802-1x.identity "ENTER_UNIMELB_USERNAME" 802-1x.password "ENTER_UNIMLEB_PASSWORD" 802-1x.anonymous-identity ""
```
My Brave browser was having DNS errors loading websites. I did ping tests which were successful: 
```bash
ping -c 3 1.1.1.1
ping -c google.com
```
Brave has a 'Use secure DNS' setting that I couldn't deselect in the security settings. There was a message saying either an admin (organisation) or policy was managing my browser. I checked my policies:
```brave
brave://policy
```
I had a policy called 'DNSOverHttps' uses the AdGuard's DNS-over-HTTPS instead of the DNS servers of Unimelb. To change this policy, we have to find the file that configures these policies. Since the 'DnsOverHttpsTemplates' has policy value 'https://dns.adguard-dns.com/dns-query', we run the following:
```bash
 sudo grep -R -n "dns.adguard-dns.com" /etc /usr/lib 2>/dev/null
```
Once we have the location, we back the JSON file up and remove the 'DNSOverHttps' policies present in the JSON file. NOTE: Do note back up the file into the same location as the actual file. Brave will read both policy files in that case and not enact any changes made to the actual policy file.
```bash
sudo cp /etc/brave/policies/managed/policies.json /etc/brave/policies/managed/policies.json.bak
sudo mv /etc/brave/policies/managed/policies.json.bak /etc/brave/policies/policies.json.bak
sudo nvim /etc/brave/policies/managed/policies.json
```
Then reload Brave. This is caused almost certainly by getting the 'debloated' Brave from pacman.
