# libmanette

The simple GObject game controller library.

## Waydroid Helper fork

[Waydroid Helper](https://github.com/waydroid-helper/libmanette) maintains this
fork for the embedded Android window. It is based on
[GNOME libmanette 0.2.13](https://gitlab.gnome.org/GNOME/libmanette/-/tree/0.2.13)
(`990f8797da563b32f15f56d5f297d9963aa59d9c`). It includes evdev hot-unplug
handling, SDL input index mapping, and per-device identifiers. The library
and its `Manette-0.2.typelib` install in Waydroid Helper's gamepad directory.

```sh
git clone https://github.com/waydroid-helper/libmanette.git
cd libmanette
git remote add upstream https://gitlab.gnome.org/GNOME/libmanette.git
```

## Overview

libmanette offers painless access to game controllers, from any programming
language and with little dependencies. 

It supports the de-facto standard gamepad, as defined by the
[W3C standard gamepad specification](https://www.w3.org/TR/gamepad/) or as
implemented by the
[SDL GameController](https://wiki.libsdl.org/CategoryGameController).
Convertion of raw gamepad events into usable ones is handled transparently using
an embedded library of mappings in the popular SDL mapping string format.

The API is inspired by the device and event handling of GDK, so anybody used to
[GTK](https://gtk.org/) should feel right at home.

## Building and Installing the Library

Meson is the buildsystem of libmanette, to build and install it run:

```
meson build
cd build
ninja
ninja install
```

## Testing the Library

libmanette comes with the manette-test tool, which will display events
from game controllers. You can run it from the build directory with:

```
demos/manette-test/manette-test
```

## Code of Conduct

When interacting with the project, the
[GNOME Code of Conduct](https://conduct.gnome.org/) applies.
