# Research: sources/cmake/Modules/FindCygwin.cmake

## Purpose
`FindCygwin.cmake` detects a Cygwin installation root on Windows so that other find-modules can search for tools installed under Cygwin.

## Important APIs/data structures
- Result variable: `Cygwin_FOUND`.
- Output variable: `CYGWIN_INSTALL_PATH`.
- Internal executable probe: `CYGWIN_BAT`.

## Control flow
On Windows, the module optionally seeds `CYGWIN_BAT` from `CYGWIN_INSTALL_PATH`, then searches for `cygwin.bat` in common install locations and registry-derived paths. It derives `CYGWIN_INSTALL_PATH` from the located batch file and marks `CYGWIN_BAT` advanced. Finally it sets `Cygwin_FOUND` true only when both the batch file and install path are available.

## Dependencies
- None beyond built-in `find_program()` and registry path support on Windows.

## Integration points
- Other modules can use `${CYGWIN_INSTALL_PATH}/bin` as an explicit search path for known Cygwin-provided executables.
- Not generally intended for normal project dependency resolution.

## Risks
- Discovery is Windows-only and assumes legacy `cygwin.bat` presence.
- No validation is done on the actual Cygwin runtime or tool usability.

## Test/build signals
- `Cygwin_FOUND` and `CYGWIN_INSTALL_PATH` are the only success outputs.
- A downstream `find_program(... PATHS ${CYGWIN_INSTALL_PATH}/bin)` is the expected follow-on verification.
