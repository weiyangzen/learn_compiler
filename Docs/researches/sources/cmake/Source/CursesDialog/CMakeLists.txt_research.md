# Research: sources/cmake/Source/CursesDialog/CMakeLists.txt

## Purpose
Defines how the `ccmake` curses UI executable is built, linked, feature-probed, and installed.

## Important APIs/Data Structures
- The target is `ccmake`, built from the UI entry point plus the widget/form implementation files.
- Key integration variables include `CURSES_INCLUDE_PATH`, `CURSES_FORM_LIBRARY`, `CURSES_LIBRARY`, `CURSES_EXTRA_LIBRARY`, `CMAKE_USE_SYSTEM_FORM`, and `CMake_JOB_POOL_LINK_BIN`.
- The script also runs `check_symbol_exists(use_default_colors "form.h" HAVE_CURSES_USE_DEFAULT_COLORS)` to control compilation of `cmCursesColor.cxx`.

## Control Flow
- The script creates the executable, adds include directories, links it either against system curses/form libraries or the bundled `cmForm` target, and propagates the resulting include/lib requirements to later checks.
- It conditionally defines `HAVE_CURSES_USE_DEFAULT_COLORS` for the color helper, optionally assigns a link job pool, marks the target as an optional component, and installs the binary.

## Dependencies
- Depends on `CMakeLib`, curses/form discovery, `CheckSymbolExists`, and optionally the bundled `cmForm` target from the local source tree.

## Integration Points
- This is the build-system bridge between the general CMake libraries and the terminal UI executable.
- Its choice between system form libraries and the bundled fallback directly affects portability and feature availability.

## Risks
- Mis-detected curses/form include paths or libraries will break `ccmake` even if the rest of CMake builds fine.
- The color feature macro must stay synchronized with `cmCursesColor.cxx` expectations.
- System-form versus bundled-form selection is a common portability fault line.

## Test/Build Signals
- Signals include successful target configuration/linking, the `HAVE_CURSES_USE_DEFAULT_COLORS` check result, and whether `ccmake` is built/installed as an optional component.
