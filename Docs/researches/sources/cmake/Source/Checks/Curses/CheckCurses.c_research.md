# Research: sources/cmake/Source/Checks/Curses/CheckCurses.c

## Purpose
Provides the minimal compile target used to verify that the discovered curses installation is actually usable.

## Important APIs/Data Structures
- The include block switches among `<ncurses.h>`, `<ncurses/ncurses.h>`, `<ncurses/curses.h>`, and `<curses.h>` based on compile definitions exported by the probe project.
- The single behavioral check is a reference to `curses_version()` in `main()`.

## Control Flow
- Compilation succeeds only if the chosen header path is valid and the linked curses library provides `curses_version()` with the expected declaration.

## Dependencies
- Depends entirely on the curses headers and libraries found by the probe project.

## Integration Points
- Integrated as the concrete source file compiled by the standalone `CheckCurses` probe target.

## Risks
- This file intentionally checks only a minimal API surface; a pass here does not prove that form or color APIs required by `ccmake` are available.
- Header/library mismatches are the main failure mode.

## Test/Build Signals
- The signal is compile/link success inside `try_compile`; there is no runtime probe.
