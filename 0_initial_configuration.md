#### For future me and others with this issue of setting up wifi on this locked down system.

Basically the linux doesnt really play nicely with the drivers and are often in disabled state on install. Sometimes it grabs the wrong driver too for this.

The only workaround I found to work is to first use a 'USB TETHERING' device (eg your android phone) and then connect to ethernet that way.

There is another layer of complexity if doing it from commandline. This is outlined below:

Commands assume that you have sbin in your PATH var. And probably doing it all in root user (su -)

## Set up usb tether.
1. PLug the phone in with a usb, and enable it on the phone setting to be usb tethered

2. Check it connected as a device. Look for another guide if it doesnt show up here.

3. Alternative, you could use a live session that does have internet access on debian and then download the .deb files to a offline usb and then try sideloading. UNTESTED
```
ip a
```
Should show a really long interface name, or usb0.

3. Make sure systemd-networkd is on
```
systemctl start systemd-networkd
systemctl enable systemd-networkd
```
4. Create an interface file so it can be assigned an IP via DHCP
```
nano /etc/systemd/network/<nameofenx>.network
```
```config
[Match]
Name=<nameofenx>

[Network]
DHCP=yes
```
5. Reload!!!
```
networkctl reload
```
6. test it
```
ping 1.1.1.1
apt update
```

## Set up Sources and DRIVER
For some reason `Trixie` doesnt have the non-free or contrib part added to the sources.

1. Enable it
```
nano /etc/apt/source.list
## usually this below:

deb http://deb.debian.org/debian/ trixie main non-free-firmware
##change to this:
deb http://deb.debian.org/debian/ trixie main contrib non-free non-free-firmware

```
2. Install dkms

```bash
apt update
apt install dkms
apt install linux-headers-$(uname -r)
apt install broadcom-sta-dkms
```



3. Load the module

The installer usually does this, but if not:

```bash
# Blacklist conflicting modules first
echo -e "blacklist b43\nblacklist b43legacy\nblacklist bcma\nblacklist brcmsmac\nblacklist ssb" | sudo tee /etc/modprobe.d/broadcom-sta-blacklist.conf

sudo modprobe wl
```

Then trigger a rebuild:

```bash
sudo dkms autoinstall
```

The conflicting modules (`b43`, `bcma`, `brcmsmac`) must be blacklisted — they fight over the same hardware and will prevent `wl` from working if loaded simultaneously.

## Use the WiFi (use network manager... or don't..!)

```
apt install network-manager
systemctl enable NetworkManager
systemctl start NetworkManager
nmtui
```


# BONUS writerdeck stuff
https://veronicaexplains.net/my-first-writerdeck/

```
apt install light acpi
usermod -aG video $USER
light -G          # get current brightness %
light -S 50       # set to 50%
light -A 10       # increase by 10%
light -U 10       # decrease by 10%
```

## browser of your needing it..

```
apt install elinks w3c
```


## other hardware keyboard backlight

*June 4, 2026, additions*
 
```bash
brightnessctl --class=leds --device='smc::kbd_backlight' set +10%

```

```bash
sudo usermod -aG video $USER

```
* add to bashrc or tmux conf
```bash
#bashrc
alias kbd-off="brightnessctl -c leds -d 'smc::kbd_backlight' set 0"
alias kbd-on="brightnessctl -c leds -d 'smc::kbd_backlight' set 100%"

```

```tmux
set -g status-right " Power: #(acpi -b | awk '{print $4, $3}' | tr -d ',') | %H:%M %d-%b "

```

```bash
tmux source-file ~/.tmux.conf

```

### d(alsa-utils)b
If you need hardware audio output (such as an audio jack or internal speakers) to function in a minimal install, the Linux kernel needs user-space mixers to unmute the channels.
 * **Install:** sudo apt install alsa-utils
 * **How to integrate:** Run alsamixer to open a pseudo-GUI in your terminal. You can use the arrow keys to unmute the master channel and adjust volumes. You can also map commands like amixer sset Master 5%+ to custom scripts or hotkeys.



### 4. Laptop Lid and Power Button Events (systemd-logind)
Because you do not have a graphical desktop environment managing your hardware events, you must ensure systemd is explicitly configured to handle physical triggers, like closing the laptop lid, to save battery.
 * Open the login daemon configuration:
   ```bash
   sudo nano /etc/systemd/logind.conf
   
   ```
 * Ensure these lines are uncommented (remove the #) and set correctly:
   ```ini
   HandlePowerKey=poweroff
   HandleLidSwitch=suspend
   HandleLidSwitchExternalPower=ignore
   
   ```
 * Restart the daemon to apply: sudo systemctl restart systemd-logind

