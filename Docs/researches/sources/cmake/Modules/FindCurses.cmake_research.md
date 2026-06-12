# Research: sources/cmake/Modules/FindCurses.cmake

## Purpose
`FindCurses.cmake` discovers a usable curses implementation, with special handling for ncurses and wide-character builds, and reports the headers, libraries, and compile flags needed for TUI applications.

## Important APIs/data structures
- Result variables: `Curses_FOUND`, `CURSES_INCLUDE_DIRS`, `CURSES_LIBRARIES`, `CURSES_CFLAGS`.
- Header availability flags: `CURSES_HAVE_CURSES_H`, `CURSES_HAVE_NCURSES_H`, `CURSES_HAVE_NCURSES_NCURSES_H`, `CURSES_HAVE_NCURSES_CURSES_H`.
- Hint variables: `CURSES_NEED_NCURSES`, `CURSES_NEED_WIDE`, compatibility `CURSES_NCURSES_INCLUDE_PATH`.
- Internal libraries: `CURSES_CURSES_LIBRARY`, `CURSES_NCURSES_LIBRARY`, `CURSES_EXTRA_LIBRARY`, `CURSES_FORM_LIBRARY`.

## Control flow
The module chooses target library names based on `CURSES_NEED_WIDE`, then probes plain curses and ncurses libraries. It decides whether to prefer ncurses using explicit hints, Cygwin-specific filesystem checks, and `check_library_exists()` probes for `wsyncup`, `cbreak`, and `nodelay`. Once the implementation is chosen, it searches for corresponding headers, optional `tinfo` and form libraries, sets compatibility variables, records which header spellings are actually present, optionally harvests compiler flags from pkg-config, and validates success with `find_package_handle_standard_args()`.

## Dependencies
- `CheckLibraryExists.cmake`
- `FindPackageHandleStandardArgs`
- Optional `PkgConfig`
- `CMakePushCheckState.cmake`

## Integration points
- Intended for legacy variable-based consumption; it does not create an imported target.
- Useful for projects that need to differentiate between curses and ncurses, or require wide-character support.

## Risks
- The implementation-selection logic is heuristic and platform-specific, especially around Cygwin and `tinfo` split libraries.
- Header presence flags depend on one chosen include root and may not represent alternate include layouts.
- No imported target means consumers must manually propagate flags and link order.

## Test/build signals
- `Curses_FOUND` with populated `CURSES_LIBRARY` and `CURSES_INCLUDE_PATH` is the validation gate.
- The header flags and `CURSES_CFLAGS` provide secondary signals that the chosen implementation matches expected includes and pkg-config metadata.
