<h1 align="center">Tokyonight GTK Theme</h1>

<p align="center">
  <img alt="Linux Logo" src="https://img.shields.io/badge/OS-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=yelow"/>
  <img alt="CSS Logo" src="https://img.shields.io/badge/Style-CSS-blue?style=for-the-badge&logo=css3&logoColor=blue"/>
  <img alt="GitHub Stars" src="https://img.shields.io/github/stars/Fausto-Korpsvart/Tokyonight-GTK-Theme?&style=for-the-badge&logoColor=red" />
  <img alt="GitHub Forks" src="https://img.shields.io/github/forks/Fausto-Korpsvart/Tokyonight-GTK-Theme?style=for-the-badge" />
  <img alt="GitHub Issues" src="https://img.shields.io/github/issues/Fausto-Korpsvart/Tokyonight-GTK-Theme?style=for-the-badge" />
  <img alt="GNU Licence" src='https://img.shields.io/github/license/Fausto-Korpsvart/Tokyonight-GTK-Theme?style=for-the-badge&logo=GNU&label=License&color=bd0000&logoColor=white'/>
</p>

A GTK theme based on the colours of [Folke's](https://github.com/folke) great theme, [Tokyonight for Neovim](https://github.com/folke/tokyonight.nvim). <br>
It builds on [VinceLiuice's](https://github.com/vinceliuice) Awesome GTK Themes, and its icons on [Gusbemacbe's](https://github.com/gusbemacbe) [Suru Plus Icon Theme](https://github.com/gusbemacbe/suru-plus).

![Tokyonight](https://raw.githubusercontent.com/Fausto-Korpsvart/Tokyo-Night-GTK-Theme/master/extra/screenshots/Tokyonight.png)

> [!NOTE]
> The theme is focused on the GNOME desktop, but supports Cinnamon, XFCE, MATE and others with generic styles.
> It also pairs well with tiling window managers such as XmonadWM, AwesomeWM and BSPWM.

## ⚙️ Requirements

The themes need these packages to render correctly:

- `sassc`, which `install.sh` uses to compile the stylesheets
- the GTK2 murrine engine
- `gnome-themes-extra`

The commands below install `sassc` and the murrine engine. Install `gnome-themes-extra` from your distribution's repositories as well.

- On Fedora run:

```sh
sudo dnf install sassc gtk-murrine-engine
```

- On openSUSE run:

```sh
sudo zypper install sassc gtk2-engine-murrine
```

- On Arch run:

```sh
sudo pacman -S sassc gtk-engine-murrine
```

- On Debian and derivatives run:

```sh
sudo apt install sassc gtk2-engines-murrine
```

## 📁 Manual Installation

- Download the [theme packs](https://www.pling.com/u/fkorpsvart) and extract them.
- Move the extracted files to these paths:
  - For GTK3: move the whole theme folder to `~/.themes`.
  - For GTK4: from the theme's `gtk-4.0` folder, copy only `assets`, `gtk.css` and `gtk-dark.css` to `~/.config/gtk-4.0`, or symlink them there.

## 🔨 Applying the Theme

- For **GTK3**, apply the theme from **GNOME Tweaks**, **Refine** or **Tuner**.
- GTK4 applications pick up the theme once `assets`, `gtk.css` and `gtk-dark.css` are in `~/.config/gtk-4.0`.
  If an application doesn't change, close and reopen it.

## 📦 Flatpak Compatibility

- Override flatpak themes to `~/.themes`:

```sh
sudo flatpak override --filesystem=$HOME/.themes
```

- Override flatpak icons to `~/.icons`:

```sh
sudo flatpak override --filesystem=$HOME/.icons
```

- Override flatpak themes to `~/.config/gtk-4.0` locally:

```sh
flatpak override --user --filesystem=xdg-config/gtk-4.0
```

- Override flatpak themes to `~/.config/gtk-4.0` globally:

```sh
sudo flatpak override --filesystem=xdg-config/gtk-4.0
```

> [!TIP]
> 💡 Use [stylepak](https://github.com/refi64/stylepak) for easier Flatpak theming.

## 🛠 CLI Installation

Clone the repository and run `install.sh` from the `themes` folder:

```sh
git clone https://github.com/Fausto-Korpsvart/Tokyonight-GTK-Theme.git
cd Tokyonight-GTK-Theme/themes
./install.sh
```

Themes are installed to `~/.themes`, or to `/usr/share/themes` when run as root.

> Combine options to pick variants, for example:

```sh
./install.sh --tweaks storm macos outline float -t green -l
```

> To set a custom theme name, use `-n`:

```sh
./install.sh -n "Tokyonight-Float-Border" --tweaks outline float
```

> [!TIP]
> 🧾 For more information, run: `./install.sh --help`

### Options

```
-d, --dest DIR          Specify destination directory (Default: ~/.themes)

-n, --name NAME         Specify theme name (Default: Tokyonight)

-t, --theme VARIANT...  Specify theme accent color variant(s) [default|green|grey|orange|pink|purple|red|teal|yellow|all] (Default: blue)

-c, --color VARIANT...  Specify color variant(s) [light|dark] (Default: All variants)

-s, --size VARIANT...   Specify size variant [standard|compact] (Default: standard variant)

-l, --libadwaita        Link installed gtk-4.0 theme to config folder for all libadwaita app use this theme

-r, --remove,

-u, --uninstall         Uninstall/Remove installed themes or links

--tweaks                Specify versions for tweaks
                        1. [moon|storm]  Moon|Storm ColorSchemes version
                        2. black         Blackness color version
                        3. float         Floating gnome-shell panel style
                        4. outline       Windows with 2px outline style
                        5. macos         macOS style windows button

-h, --help              Show help
```

## 🎨 Icons

The `icons` folder contains four icon themes based on the Suru icon set:

| Icon theme | Folder colour |
| ---------- | ------------- |
| `Tokyonight-Dark` | blue `#7aa2f7` |
| `Tokyonight-Dark-Cyan` | slate `#414868` |
| `Tokyonight-Moon` | dark blue `#394b70` |
| `Tokyonight-Light` | blue `#7aa2f7` |

`install.sh` doesn't install them, but it sets each installed theme's `IconTheme` to the matching one: `Tokyonight-Light` for light themes, `Tokyonight-Moon` with the `moon` tweak, and `Tokyonight-Dark` otherwise. From the root of the cloned repository, copy the ones you want to `~/.icons`:

```sh
mkdir -p ~/.icons
cp -a icons/Tokyonight-Dark ~/.icons/
```

To install all four, run `cp -a icons/* ~/.icons/`. For a system-wide install, copy them to `/usr/share/icons` with `sudo`.
Use `cp -a`, not `cp`: the icon themes rely on thousands of symlinks, and each one is about 89 MB.

Then apply the icon theme from **GNOME Tweaks**, **Refine** or the terminal:

```sh
gsettings set org.gnome.desktop.interface icon-theme 'Tokyonight-Dark'
```

> [!NOTE]
> Tweaks lists the themes by their internal name, such as `oomox-Tokyonight-Dark`, and shows `Tokyonight-Dark` and `Tokyonight-Dark-Cyan` under the same name.
> `gsettings` uses the folder name, so use it to pick between those two.
> Icons missing from the set fall back to Yaru, then to the GNOME and hicolor themes. Install Yaru for the most complete coverage.

For Flatpak apps, run the `~/.icons` override from [Flatpak Compatibility](#-flatpak-compatibility).

## 🔠 Abbreviation Cheat Sheet

What the suffixes in the theme names mean:

| Abbreviation example | Explanation of abbreviations |
| -------------------- | ---------------------------- |
| Theme-Name-B-MB | `Bordered` Theme and window `macOS Buttons` |
| Theme-Name-B-LB | `Bordered` Theme and window `Legacy Buttons` |
| Theme-Name-B-GS | `Floating` and `Bordered` Theme for `Gnome Shell` |
| Theme-Name-BL-MB | `Borderless` Theme and window `macOS Buttons` |
| Theme-Name-BL-LB | `Borderless` Theme and window `Legacy Buttons` |
| Theme-Name-BL-GS | `Borderless` Theme decoration for `Gnome Shell` |

## 🔗 More Neovim-Inspired GTK Themes

| Neovim Colorschemes for GTK | GitHub | Pling |
| --------------------------- | ------ | ----- |
| Catppuccin GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Catppuccin-GTK-Theme) | [Package](https://www.pling.com/p/1715554/) |
| Everforest GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Everforest-GTK-Theme) | [Package](https://www.pling.com/p/1695467/) |
| Gruvbox GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Gruvbox-GTK-Theme) | [Package](https://www.pling.com/p/1681313/) |
| Kanagawa GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Kanagawa-GKT-Theme) | [Package](https://www.pling.com/p/1810560/) |
| Material GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Material-GTK-Themes) | [Package](https://www.pling.com/p/1706139/) |
| Nightfox GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Nightfox-GTK-Theme) | [Package](https://www.pling.com/p/1929101/) |
| Osaka GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Osaka-GTK-Theme) | [Package](https://www.pling.com/p/2284009/) |
| Rose Pine GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Rose-Pine-GTK-Theme) | [Package](https://www.pling.com/p/1810530/) |
| Tokyonight GTK Theme | [Source](https://github.com/Fausto-Korpsvart/Tokyonight-GTK-Theme) | [Package](https://www.pling.com/p/1681315/) |

## Acknowledgements

Thanks to [@telometto](https://github.com/telometto) for the alternative way to apply themes in `Flatpak`.<br>
Thanks to [@f1yn](https://github.com/f1yn) for fixing the active and inactive borders in the new version of `Cinnamon`.<br>
Thanks to [@eeeXun](https://github.com/eeeXun) for the hint that fixed the `MATE Desktop` window control buttons.<br>
Thanks to [@Icy-Thought](https://github.com/Icy-Thought), [@D3vil0p3r](https://github.com/D3vil0p3r) and everyone who has packaged these themes for Nix and the AUR.

## Support

[![PayPal Support](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypalColor=white)](https://www.paypal.com/donate/?hosted_button_id=LKVTXNA36FTV4)
