# USB ZIXchiver Addon

USB sticks and disks in the file manager of [ZIXchiver](https://github.com/wahyu6070/zixchiver) and [zimux](https://github.com/wahyu6070/zimux), without root:

- NTFS (disks from Windows)
- exFAT and FAT32
- EXT4, EXT3 and EXT2 (Linux)

Files are read and written. A disk with several partitions shows them as folders. Disk images (`backup.img`) open like a drive.

## Install

In the app: **Settings > Addons > USB > Install**. Or download the APK from the
[latest release](https://github.com/zixchiver/usb-zixchiver-addon/releases/latest) and open it.

Needs **ZIXchiver 2.0** or **zimux 1.4.9**, or newer, and a phone with USB OTG. The addon has nothing to open: plug in a drive, and it is in the side menu of the file manager.

## Good to know

- Android asks once whether the app may use the drive.
- A drive may be pulled out at any time, unless something is still being copied to it.
- What Android can open itself, it opens itself: then the drive is among the phone's storages.
- A disk that Windows hasn't let go of (Fast Startup, hibernation) can only be read, and so can an EXT disk that was pulled out while something was written.
- Not yet: APFS and HFS+ (Mac), BitLocker, LUKS, Btrfs, XFS.

## The drivers

They are programs of their own, which the addon runs: [NTFS-3G](https://github.com/tuxera/ntfs-3g) and fuse2fs of
[e2fsprogs](https://e2fsprogs.sourceforge.net), both under the [GPL version 2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html), and
[FatFs](https://elm-chan.org/fsw/ff/). Their source, with everything that was added, is in `usb-drivers-source.tar.xz` of the same release.

## Problems

Please open an [issue](https://github.com/zixchiver/usb-zixchiver-addon/issues) with the version of the addon and of the app, your phone, and the kind of drive.
Before anything important is written to a disk, have a copy of it.
