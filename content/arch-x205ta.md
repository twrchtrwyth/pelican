---
Title: Arch on an Asus X205TA
Date: 2026-12-03
Author: Wil Ifan
Category: linux
Tags: linux, arch
Slug: arch-x205ta
Status: published
Summary: How to install Arch Linux on an Asus X205TA
---

This guide covers the specifics of getting Arch running on this weird little laptop, which uses a 32-bit bootloader to launch a 64-bit OS.
As far as laptops go, it's nothing to write home about, feels flimsy, and has exceptionally puny storage---but it's thin, light, and the battery life
is outstanding (even with a slightly knackered third-party replacement).


# Creating the bootable USB

Fundamentally this is largely the same process as in the official guide, but a 32-bit bootloader must also be added to the bootable medium (USB drive in my case).
To do this, a second machine running a version of Linux is necessary (there are probably ways to do it on other operating systems, but I'm not interested).
We use this to generate a `bootia32.efi` file we will later transfer to the live installation USB.

First, download this [grub.cfg][] file.
Before the next step, you must edit this `grub.cfg` file and ensure all instances of `ARCH_YYYYMM` match those of the ISO you are installing.

Once this is done, in the same directory as the `grub.cfg` file run the following command:

```sh
grub-mkstandalone -v \
    -d /usr/lib/grub/i386-efi \
    -O i386-efi \
    --modules='part_gpt part_msdos' \
    --fonts=unicode \
    --locales=uk \
    --themes='' \
    -o ./bootia32.efi \
    /boot/grub/grub.cfg=./grub.cfg
```

Next, prepare the USB:

```
# Typically on my machine the USB shows up as /dev/sdb - adjust as necessary.
mkfs.vfat -F 32 /dev/sdb1 -n ARCH_YYYYMM
mkdir /tmp/usb
mount /dev/sdb1 /tmp/usb
mkdir /tmp/iso
mount path/to/archlinux.iso /tmp/iso -o loop
cp -rv /tmp/iso/* /tmp/usb
# Then copy bootloader over
cp -v path/to/bootia32.efi /tmp/usb/EFI/BOOT/
umount /tmp/iso
umount /tmp/usb
```


# Installing

Follow the guide at the [Arch Wiki][].  To access the bios to load the USB, mash F2 as the laptop loads.
(I tried using the `archinstall` script, but this created issues as I couldn't figure out how to mount and `chroot` into the file system afterwards.)

To connect to the network via `iwctl`:

```sh
iwctl
[iwd]# station wlan0 scan
[iwd]# station wlan0 connect ssid  # Input password when prompted.
[iwd]# exit
```

Once installed as per the guide, in order to render the system bootable it is necessary to `chroot` into the installed file system to install and configure `grub`.
Note that the drive names might differ depending on how you partitioned them during the installation.

```sh
mount /dev/mmcblk2p2 /mnt
mount /dev/mmcblk2p1 /mnt/boot  # This is the EFI partition.
arch-chroot /mnt
grub-install \
    --target=i386-efi \
    --efi-directory=boot \
    --bootloader-id=grub_uefi \
    --recheck
grub-mkconfig -o boot/grub/grub.cfg
```

Additionally, whilst "chrooted", to stop a very long hang when booting, mask the following services:

```sh
systemctl mask tpm2.target
systemctl mask dev-tpmrm0.device
```

Also be sure to install a way of connecting to a wireless network as the laptop has no ethernet port (if you forget to do this, just boot from the live USB
again and chroot in to install after reconnecting with the network using iwctl):

```sh
pacman -S networkmanager iwd
```

Then configure them to start on boot:

```sh
systemctl enable NetworkManager
systemctl enable iwd
```

Also install a text editor:

```sh
pacman -S micro
```


# Booting

## Setting iwd as network manager wifi backend

I don't actually know if this is necessary, but it works.

```
# /etc/NetworkManager/conf.d/wifi_backend.conf
[device]
wifi.backend=iwd
```

## Connecting to the network

```sh
nmcli device wifi list
nmcli device wifi connect ssid --ask
ping ping.archlinux.org  # To test connection
``` 

## Next steps

Install various packages required/desirable for a desktop environment:

```sh
pacman -S xorg xorg-xinit xterm i3-wm i3status i3blocks i3lock rofi feh dunst picom polybar
```

Here is my `.xinitrc`:

```sh
#!/bin/sh

prefix="/usr"
exec_prefix="${prefix}"
xrdb="xrdb"
xinitdir="/etc/X11/xinit"
xclock="xclock"
term="alacritty"
kb="gb"
wm="i3"
xmodmap="xmodmap"

userresources="$HOME/.Xresources"
usermodmap="$HOME/.Xmodmap"
sysresources="$xinitdir/.Xresources"
sysmodmap="$xinitdir/.Xmodmap"

# merge in defaults and keymaps

if [ -f "$sysresources" ]; then
    if [ -x /usr/bin/cpp ] ; then
        "$xrdb" -merge "$sysresources"
    else
        "$xrdb" -nocpp -merge "$sysresources"
    fi
fi

if [ -f "$sysmodmap" ]; then
    "$xmodmap" "$sysmodmap"
fi

if [ -f "$userresources" ]; then
    if [ -x /usr/bin/cpp ] ; then
        "$xrdb" -merge "$userresources"
    else
        "$xrdb" -nocpp -merge "$userresources"
    fi
fi

if [ -f "$usermodmap" ]; then
    "$xmodmap" "$usermodmap"
fi

# start some nice programs

if [ -d "$xinitdir"/xinitrc.d ] ; then
	for f in "$xinitdir/xinitrc.d"/?*.sh ; do
		[ -x "$f" ] && . "$f"
	done
	unset f
fi

# Key repeat delay (ms) and rate (Hz)
xset r 200 30
setxkbmap "$kb" -option compose:menu,shift:both_capslock,caps:escape
feh --bg-fill ~/pictures/plan9_bg_black_x220.png &
exec conky &
exec "$wm"
```

Some other nice packages:

```sh
pacman -S cmus dillo netsurf fastfetch irssi zsh links mpv tlp ufw typst wget rsync openssh zathura conky
```

[Arch Wiki]: https://wiki.archlinux.org
[grub.cfg]: https://link.to.file
