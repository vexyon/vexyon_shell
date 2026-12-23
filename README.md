<div align="center">

# Vexyon Shell

**A from-scratch Wayland desktop shell for Hyprland — lightweight, fully themeable, and 100% configurable from the UI. No dotfiles required.**

[![Version](https://img.shields.io/badge/version-3.0-8a2be2)](CHANGELOG.md)
[![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?logo=archlinux&logoColor=white)](https://archlinux.org)
[![CachyOS](https://img.shields.io/badge/CachyOS-supported-00a693)](https://cachyos.org)
[![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?logo=hyprland&logoColor=black)](https://hypr.land)
[![Quickshell](https://img.shields.io/badge/built%20with-Quickshell-41cd52?logo=qt&logoColor=white)](https://quickshell.org)
[![Wayland](https://img.shields.io/badge/Wayland-FFBC00?logo=wayland&logoColor=black)](https://wayland.freedesktop.org)

<br>

![Vexyon Shell — app launcher](assets/screenshots/launcher.webp)

</div>

Vexyon is a complete desktop shell built from scratch in QML on [Quickshell](https://quickshell.org): bar, launcher, panels, settings, lock screen, OSD and even the login greeter are one cohesive, themed system — not a collection of separate tools. Everything is configured from the built-in Settings app; you never have to touch a config file.

---

## ✨ Showcase

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/dashboard.webp" alt="Clock, calendar and weather dashboard"><br>
      <sub><b>Dashboard</b> — clock, calendar and weather with hourly forecast</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/settings.webp" alt="Settings — bar widget editor"><br>
      <sub><b>Settings</b> — add, remove and reorder bar widgets from the UI</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/wallpaper-picker.webp" alt="Wallpaper picker carousel"><br>
      <sub><b>Wallpaper picker</b> — browse and search your wallpapers</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/lockscreen.webp" alt="Lock screen over blurred wallpaper"><br>
      <sub><b>Lock screen</b> — blurred wallpaper, themed clock and status pills</sub>
    </td>
  </tr>
</table>
</div>

---

## Features

- **100% configurable from the UI** — the Settings app covers wallpaper, themes, typography & motion, bar layout, keybinds, audio, network, displays and behavior. Changes apply live: a small bridge regenerates the Hyprland config and reloads it for you. No dotfile editing, ever.
- **HDR per monitor** — Settings → Displays has a real HDR switch per monitor (Hyprland `cm = "hdr"` with 10 bits, plus SDR brightness and saturation inside HDR); monitors whose EDID declares no HDR say so. With it on, the whole desktop is in HDR, HDR videos show in HDR in any program that supports it (Chromium-based browsers included) and nothing changes mode on going fullscreen. With HDR off on every monitor, fullscreen HDR games and videos still switch to HDR on their own (Hyprland AutoHDR), except in Chromium-based browsers (Brave, Brave Origin, Vivaldi, Chrome, Chromium, Edge, Opera, Helium… and their web apps), which are excluded on Hyprland 0.56 or newer because that switch blanked the screen on NVIDIA.
- **Fully themeable** — 26 bundled themes (among them Catppuccin, Tokyo Night, Gruvbox, Rosé Pine, Kanagawa, Solarized, AMOLED, Crimson Voltage and the rest of Omarchy's set: Ethereal, Flexoki Light, Hackerman, Last Horizon, Lumon, Lupine, Matte Black, Miasma, Osaka Jade, Retro 82, Ristretto, Solitude, Vantablack, White) plus a theme store (which also has Nord and Everforest). The active theme drives the whole desktop: bar, panels, OSD, lock screen, greeter and even Hyprland window borders recolor instantly on switch.
- **Modular bar** — add, remove and reorder widgets per section: workspaces, clock, weather, media controls, focused window, system tray, CPU/RAM/temperature, battery, notifications and more.
- **Custom greetd greeter** — the login screen is part of the shell and stays in sync with your theme, language and keyboard layout.
- **Multimedia keys + themed OSD** — volume, brightness, mic mute and media keys work out of the box, with a clean bottom-center OSD that follows your theme. Event-driven (MPRIS and PipeWire handled in-process — no `playerctl`/`wpctl` spawning).
- **Dynamic iGPU pinning for hybrid laptops** — on iGPU + NVIDIA machines the session runs pinned to the iGPU; a udev hotplug handler re-decides on display hotplug, so plugging an external monitor wired to the dGPU works without reboot or re-login. No daemons, no polling.
- **Built-in everything** — app launcher, file manager, clipboard history, screenshot tool with region crop, notification center, quick settings, media / volume / network / battery / system-monitor panels, power menu and a keybind editor.
- **File manager (Super+E)** — copy, cut and paste go through the system clipboard, so they work between file manager windows and with other apps and file managers; your Desktop, Documents, Downloads, Pictures, Music and Videos folders, found by their real name in your home in the shell's language (Escritorio, Documentos, Descargas… in Spanish) and shown as they are named on disk; **sorting** by name (natural: `photo2` before `photo10`), size, date modified or type, ascending or descending, with folders first or mixed (the sort button in the toolbar or right-click → *Sort by…*; remembered), and the list view shows each file's size and date; sidebar bookmarks you add with right-click → *Add to Sidebar* or by dragging a folder into the sidebar (the same bookmarks GTK file dialogs use); folder icons — a symbol on each user folder and a library of 260 symbols, or your own SVG/PNG, for any folder (right-click → *Customize Folder Icon*). It is also **the file chooser of every app**: a browser's *Upload*, *Save as*, GTK and portal apps, and the shell's own pickers (the VM manager's *Browse*, the profile photo), open it instead of the GTK dialog.
- **A wallpaper for every theme.** Vexyon ships one image per theme and copies them once into your wallpapers folder as ordinary files (`vexyon-<theme>.jpg`). While one of them is your wallpaper it changes with the theme; an image of your own is never changed. Delete any of them and it does not come back — not on an update, a rebuild or a reinstall. A theme installed from the store brings its own.
- **Lock screen with PAM auth** — blurred wallpaper backdrop, themed clock, avatar and status pills (keyboard layout, battery, weather).
- **i18n** — English and Spanish, switchable live from Settings (dates, weather and all UI strings included).
- **Virtual machines** — a built-in VM manager (Super+V) on libvirt/QEMU, laid out like VirtualBox: the VM list on the left, which you can arrange in folders like VirtualBox's groups (drag a VM onto a folder, drag VMs and folders to reorder them, click a folder to fold it; a folded folder shows how many of its VMs are running; folders only arrange the list, the VMs are not changed), and, on the right, a clean summary (state, OS, RAM, CPU, disk, network) with Start, Pause, Shut down and the display; settings in General, System, Display, Storage, Network, Ports and USB, Shared folders and Snapshots, each with its basics first and an "Advanced options" fold; an **Expert mode** that opens them all and shows the libvirt XML (editable) and the QEMU command line; a short creation wizard with an "Advanced" fold (firmware, TPM, chipset, disk bus, network card). Create, start, stop, snapshots, shared folders, TPM for Windows 11, OVA import/export, NAT/host-only/internal networks and a graphical display window. Each network adapter is **NAT** (the default), **Bridged** (on your local network with its own address; Vexyon makes the bridge itself with macvtap on your wired card, so your own connection is never touched — this computer cannot reach its own bridged VMs, a macvtap limit; over Wi-Fi a bridge cannot work and the VM manager says so) or **Private NAT with port forwarding** (like VirtualBox's NAT, through passt). It all works next to Docker and a closed firewall: Bridged and Private NAT need no firewall rule, and NAT networks are set up as described below. Card model, MAC address and IP addresses are in each adapter's advanced options. **VMs that install themselves:** the wizard reads the ISO and, if it is Windows (10, 11, Server 2019, 2022 or 2025), Ubuntu, Debian, Kali, Fedora (Everything), RHEL and its family, or Arch, it asks for a user and a password — and the edition or the desktop — and the VM ends installed, with its drivers and the guest tools; the disc with the password is deleted. Other systems are installed as always, by hand. **Optimize** (System) gives an existing Windows VM what a new one has, except the bus of its disk and its network card; it must be off, and its previous definition is saved in `~/.local/share/vexyon/vm-backup`. The display of a VM follows its window, on Windows and on Linux. **Vexyon Guest Tools:** a disc for Windows and Linux guests that installs the virtio drivers, the SPICE and QEMU agents, shared folders and Vexyon's own agent. VMs that install by themselves get it on the way; if a VM starts without the tools, the disc is put into its CD drive by itself and you are told (once, and it can be silenced per VM); a button does it too. In Windows, open the disc and run `vexyon-guest`; in Linux, `sudo mount /dev/disk/by-label/VEXYON_TOOLS /mnt && sudo sh /mnt/install.sh` (apt, dnf, pacman, zypper and apk; on NixOS it shows what to add to the configuration). The **shared clipboard** carries text, images and **files and folders: Ctrl+C on one side, Ctrl+V on the other, both ways**, with the progress bar of whichever file manager pastes. Nothing crosses before it is pasted, only what was copied can be read, and it is turned off per VM. **Drag and drop:** drop files and folders on the VM's window (they go to its desktop on Windows, to Downloads on Linux), or drag them out of it from Windows and from X11 desktops; under Wayland inside the VM, drop them on its “Host computer” icon, which sends them to your Downloads. **Shared folders** (virtiofs) work on Linux and on Windows, where they show up as a drive. **3D acceleration** is on in new Linux VMs: they draw with this computer's GPU, which goes on using it (virtio-gpu with virgl, OpenGL); if a start with 3D fails, the VM starts without it and says so. **Start with 3D acceleration** does it for one start on the dedicated GPU of a hybrid laptop. Vulkan (Venus) only works if libvirt's seccomp was turned off for all VMs, which Vexyon does not do; the native context for Intel and AMD is there as an experimental option. Windows guests have no 3D: the drivers that exist need a patched QEMU or that same protection off, and Windows in test mode. **GPU passthrough (VFIO):** with two or more GPUs and the IOMMU on, a GPU that does not drive this computer's display and has its own IOMMU group can be given to a VM (Vexyon checks that nothing here is using it before each start); with a single GPU it is not offered, and the Display section says why. **Video memory** is adjustable for QXL (up to 64 MiB, two 4K screens), VGA, VMware SVGA and Bochs displays; virtio-gpu has none to set. **Snapshots** show as a tree, marking the one the current state comes from. **Linked clones** take seconds and almost no space: the disk becomes a frozen base and each VM writes to its own difference disk. **Disk tools:** enlarge (also while the VM runs), compact, convert between qcow2 and raw, and export a copy as VDI (VirtualBox), VMDK (VMware), qcow2 or raw. USB devices passed to a VM act as filters (vendor and product, any port; a missing one does not stop the VM from starting). **Record the VM window** with the screen recorder. Settings → Virtualization lists what VMs cannot do here (seamless mode, 3D in Windows guests, bridging over Wi-Fi…).
- **Screen recording (Super+R)** — record a whole screen (whatever workspace it shows), one window or a region; with system sound, the microphone, or both in one track; at native size or scaled to 1440p/1080p/720p, at the screen's rate or a fixed 60/30 fps.
- **Calculator (Super+Shift+C)** — a quick calculator on the focused screen; nothing runs while it is closed.
- **Optional modules, switched from Settings** — virtual machines, Bluetooth and screen recording are installed and on by default; turn off what you don't use in **Settings → Modules** and its background services stop starting. [More below](#optional-modules).
- **Lightweight by design** — event-driven services, timers that only run when their widget is on screen, minimal external dependencies.

## Requirements

- **Arch Linux** or **CachyOS** (Arch-based)
- **Hyprland** on Wayland

Vexyon is built to be installed on a **minimal base install** — the installer pulls in its own dependencies (Hyprland, Quickshell, greetd, etc.) via `pacman`.

For virtual machines the CPU's hardware virtualization (Intel VT-x or AMD-V/SVM) has to be turned on in the firmware (BIOS/UEFI) settings. That is the one thing no installer can do; Settings → Virtualization tells you if it is off.

## Installation

```bash
sudo pacman -S git
git clone https://github.com/vexyon/vexyon_shell.git
cd vexyon_shell
sudo chmod +x install.sh
./install.sh
sudo reboot
```

> **Note:** run `install.sh` as your normal user, **not** with sudo — it will ask for elevation only where needed. Only the `chmod` line uses sudo.

After the reboot, pick the **Vexyon** session at the greeter and you're in.

### What the installer sets up

Everything every feature needs — nothing has to be installed, enabled or edited by hand afterwards:

- **The desktop:** Hyprland, Quickshell, the greetd login screen, portals, polkit agent, PipeWire, fonts, cursors and the rest of the shell's dependencies.
- **Virtual machines:** `libvirt`, `qemu-desktop` (kept as is if you already have another QEMU), `virt-viewer`, `dnsmasq`, `swtpm`, `virtiofsd`, `edk2-ovmf`, `passt` (Private NAT adapters) and, only if no `iptables` command exists, `iptables`; the discs for the VMs, in `/usr/local/share/vexyon`: `virtio-win.iso` (Fedora's official virtio-win 0.1.302, about 880 MB, whose drivers Windows needs to be installed) and `vexyon-tools.iso` (Vexyon Guest Tools, made on your computer from this repository, that ISO and WinFsp 2.2 from its GitHub releases). Both downloads are checked against their SHA-256 — they are only in the AUR as packages; a failed one leaves the disc out and the VM manager says so); the libvirt daemon (started at boot, then on demand), your user in the `libvirt` group, libvirt's default NAT network, libvirt's iptables firewall backend (always, so a Docker or ufw installed later does not cut the VMs' NAT: libvirt then keeps its rules in its own `LIBVIRT_*` chains and Docker's rules are not touched), and — with the NVIDIA driver — the NVIDIA device nodes in libvirt's `cgroup_device_acl` (`/etc/libvirt/qemu.conf`), which 3D-accelerated VMs need.
- **Bluetooth:** `bluez` and its service (it only runs when an adapter is present).
- **Screen recording:** `wf-recorder`.
- **The rest:** `hyprpicker` (color picker), `pacman-contrib` (update counter), `libpulse` and `psmisc` (audio and privacy widgets), `xdg-user-dirs` (the file manager's user folders), `exfatprogs`, `dosfstools` and `ntfsprogs` (formatting USB drives from the file manager; each only if its `mkfs` is missing, so an `exfat-utils` or an older `ntfs-3g` that already formats is kept — on mirrors from before Arch split `ntfsprogs` out, `ntfs-3g`), NetworkManager enabled when nothing else manages the network.
- **Vexyon's helpers:** small Rust programs (`rust/`), compiled on your computer during the installation — about a minute the first time, with an internet connection for their libraries (crates.io). It needs `rust` (only if you have no `cargo`; a `rustup` you already use is kept), `gcc`, `pkgconf` and `dbus`. They go to `~/.config/vexyon/bin`, linked in `~/.local/bin`; the build is kept in `~/.cache/vexyon` (about 70 MB, safe to delete) so updates are quick. If the build fails the installer stops before changing your installed shell. Vexyon no longer needs Python; the packages it installed before (`python-pillow`, `python-gobject`) are left alone.
- **File chooser and portals:** `vexyon-portal` and `vexyon-pick` in `/usr/local/lib/vexyon`, their D-Bus service and `vexyon.portal`, and `/etc/xdg/xdg-desktop-portal/hyprland-portals.conf` (file choosers → Vexyon, GTK as fallback) — only if that file does not exist yet or is Vexyon's; if it is yours the installer says so and leaves it. `/etc/systemd/user/vexyon-session.target`, which the shell starts at login to bring up `graphical-session.target` — `xdg-desktop-portal` 1.21 and later refuses to start without it, which broke every file chooser and screen share with *"startup job failed"*. See [File manager](#file-manager).
- **Settings → Modules:** a small root-owned helper (`/usr/local/lib/vexyon/vexyon-modules`), its polkit action, a boot unit (`vexyon-modules.service`) and one systemd drop-in per module service — see [Optional modules](#optional-modules).

Already-configured things are respected: a masked service stays masked, an existing libvirt setup with modular daemons is left alone, a `firewall_backend` or `cgroup_device_acl` you wrote is not touched, and NetworkManager is not enabled if another network manager is active. The installer does not create your user folders (`~/Desktop`, `~/Escritorio`…): the shell does, once, in its language — see [File manager](#file-manager).

### Updating

Pull and run the installer again. It is idempotent: it installs only what is missing, keeps your `shell.json` and every choice made in Settings (modules included), and never restarts your session.

```bash
cd vexyon_shell
git pull
./install.sh
```

## File manager

- **Clipboard.** Files you copy or cut are served by `wl-copy` (from `wl-clipboard`), so they stay on the clipboard after the file manager window closes and across a shell restart, until something else is copied. Like any Wayland clipboard, it ends with the session unless a clipboard manager keeps it. Pasting never overwrites: a name that already exists is skipped and the card offers **Keep both**; pasting into the same folder makes a copy named "name (copy)".
- **File chooser for every app.** When an app asks for a file or a folder through the desktop portal — a browser's *Upload*, *Save as*, GTK apps, Flatpaks — a Vexyon file manager window opens in pick mode: Open / Save / Select, the app's file-type filters, a name field when saving (replacing a file asks first), Esc or closing the window cancels. Behind it are `vexyon-portal`, an `xdg-desktop-portal` FileChooser backend started over D-Bus only when an app asks (it exits 30 s later), and `vexyon-pick`, which asks your running shell; the portal configuration puts it first for file choosers with `xdg-desktop-portal-gtk` as the fallback, used automatically when the shell is not running. The session exports `GTK_USE_PORTAL=1` so GTK 3 apps and Firefox go through the portal (Chromium-based browsers already do).
- **New folder, new file.** Right-click on the background → *New folder* / *New file*, the **+** button or Ctrl+Shift+N ask for the name first (a free one such as "New folder 2" is suggested and selected), say so if it already exists or is not valid, then create it and select it in the list.
- **Trash on every drive.** Deleting on another internal drive goes to that drive's own trash folder (`.Trash-1000`, the freedesktop rule: moving to your home would copy the whole file), and **Trash** in the sidebar shows them all together: restore puts a file back where it was on its drive, *Empty trash* empties every one. On an **external drive** (a USB stick or disk) nothing goes to a trash folder: the file manager says the file will be deleted permanently and asks first. Shift+Delete deletes permanently anywhere, after asking.
- **Formatting a USB drive.** Right-click a USB stick or disk under *Devices* → **Format drive…** (a drive Linux cannot read is listed there too, as *Not readable*; clicking it offers the same). Pick a name and a format — **exFAT** (the default: Windows, macOS and Linux), **FAT32** (older devices; files up to 4 GB), **NTFS** (Windows) or **ext4** (Linux) — and press *Erase and format* twice. It leaves one partition with that file system and opens it. Only USB and removable drives can be formatted, never one holding a system folder or swap. It goes through udisks2 (`vexyon-format`) like GNOME Disks, without a password from your own session; what is mounted or unlocked on the drive is unmounted and locked first.
- **User folders.** Created once, in the shell's language, when you close the welcome screen (where the language is picked): `Desktop`, `Documents`, `Downloads`… in English, `Escritorio`, `Documentos`, `Descargas`… in Spanish, plus the folders for wallpapers, screenshots and screen recordings inside them. Never created again by Vexyon — not on an update, a rebuild or a reinstall. **They stay in the shell's language:** `~/.config/user-dirs.dirs` (where apps look for Documents, Downloads, the Desktop…) is kept on the shell's names at every shell start, language change and file manager window, and right after you delete, rename or create a folder in your home from the file manager. So an app that saves there (a browser, Wine, Proton or Steam, which make the Desktop, Documents, Downloads… all at once) makes `Documents` under an English shell, never `Documentos`. An EMPTY default folder in the other language is renamed to the shell's name (or removed, when that one already exists); one with anything inside is yours and is never touched, and neither are symlinks, bookmarked folders or paths you chose. The same goes for the screenshot, recording and wallpaper folders. A folder made with the shell's name is back in the sidebar with its symbol. A `~/.config/user-dirs.conf` with `enabled=False` (written by the shell and the installer if you have none) stops `xdg-user-dirs-update`, which runs at every login before the shell, from creating folders in the system's language; delete it if you want that tool back.
- **Where things are kept.** Bookmarks: `~/.config/gtk-3.0/bookmarks` (shared with GTK file dialogs, Nautilus and Thunar; lines Vexyon cannot show, like `sftp://`, are kept). Folder icons: `~/.local/share/vexyon/folder-icons.json` and, for your own images, a sanitised copy in `~/.local/share/vexyon/folder-icons/`. Nothing is written inside your folders.

## Optional modules

**Settings → Modules** lists the parts of Vexyon you can turn off. All of them are installed and **on** by default.

| Module | When it is off | Applies |
|---|---|---|
| **Virtual machines** | The VM manager and its bar widget are gone, and libvirt's services (`libvirtd`, `virtlogd`, `virtlockd`, `libvirt-guests` and their sockets) no longer start. | at the next restart |
| **Bluetooth** | The Bluetooth controls are gone and `bluetooth.service` no longer starts, so Bluetooth devices do not connect. | at the next restart |
| **Screen recording** | The recorder, its shortcut target, launcher entry and bar indicator are gone. It has no background service. | immediately |

- **Turning a module off never removes anything.** Packages stay installed; VMs, disks, networks, snapshots and Bluetooth pairings are kept. Turning it back on needs no download and no command — just the restart.
- **Nothing is stopped mid-session.** A module with services changes at the next boot, so a running VM or a connected headset is never pulled away. The card says "On until the next restart" while a change is pending.
- **System changes need your password once.** The switch asks through the normal polkit dialog; the only thing it can do is record that module choice.
- **Shared services are respected.** If other software you installed uses the same service — virt-manager or cockpit-machines for libvirt, GNOME, Plasma or Blueman for Bluetooth — that service keeps starting even with the module off; only Vexyon's part is hidden. The card names the software.
- **Always on:** the bar, launcher, panels, notifications, lock and login screens, wallpaper, clipboard history, night light, audio, networking and power. Tools like the calculator, screenshots, the color picker and the file manager run only while you use them.

---

<div align="center">

## Support & Socials

Follow the project, or help keep development going — every bit of support is genuinely appreciated 💚

<br>

[![TikTok](https://img.shields.io/badge/TikTok-@vexyon.dev-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@vexyon.dev?is_from_webapp=1&sender_device=pc)
[![Instagram](https://img.shields.io/badge/Instagram-@vexyon.dev-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/vexyon.dev/)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20the%20project-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/vexyon)

<sub>If Vexyon makes your desktop nicer, a coffee on Ko-fi is an optional but lovely way to support its development ☕</sub>

</div>
