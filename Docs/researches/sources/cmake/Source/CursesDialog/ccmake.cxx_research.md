# Research: sources/cmake/Source/CursesDialog/ccmake.cxx

## Purpose
Implements the terminal entry point for the curses-based CMake UI. It handles help/documentation mode, argument preprocessing, curses initialization, screen-size validation, UI object creation, message routing, and the main interaction loop.

## Important APIs/Data Structures
- The main entry point is `main`, with a non-Windows `onsig` resize handler tied to `SIGWINCH`.
- Important collaborators are `cmDocumentation`, `cmCursesForm`, `cmCursesMainForm`, `cmSystemTools`, and the global `cmCursesForm::CurrentForm` pointer used for resize and lifecycle coordination.

## Control Flow
- Startup initializes stdio and argument encoding, discovers CMake resources, and either prints documentation/help or proceeds into UI mode.
- UI mode strips `-debug`, resolves a cache/build directory from `-B` or the logical working directory, initializes curses and colors, checks minimum terminal size, constructs `cmCursesMainForm`, and loads the cache.
- Once the form exists, the program wires stdout/stderr/message callbacks into form methods, initializes the UI, optionally runs configuration, renders the screen, processes user input, and then tears the curses session down cleanly.

## Dependencies
- Depends on curses, `cmCurses*` UI classes, `cmake`/documentation infrastructure, `cmSystemTools`, encoding helpers, and `cmState`.

## Integration Points
- This is the top-level integration point for the entire curses dialog subsystem.
- It also connects generic CMake diagnostic/progress callbacks into the terminal UI so the UI can surface configuration messages interactively.

## Risks
- Terminal initialization and teardown are fragile; failures here can leave the user’s terminal in a bad state if cleanup paths regress.
- Screen-size gating and signal-based resize handling are platform-sensitive.
- Because global callbacks are rebound into the form, lifetime/order bugs can easily become use-after-free issues.

## Test/Build Signals
- Signals include visible help output, terminal-size rejection messages, cache-load failures, debug-mode behavior, and the interactive UI loop itself.
