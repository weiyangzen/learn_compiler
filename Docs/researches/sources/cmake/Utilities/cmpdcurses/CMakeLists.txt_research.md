# Research: sources/cmake/Utilities/cmpdcurses/CMakeLists.txt

## Purpose
This `CMakeLists.txt` builds the vendored `cmpdcurses` static library used by the project. It constrains the build to Windows, suppresses third-party warnings, enumerates the PDCurses source set, and publishes the include directory.

## Important APIs/Data Structures
- `project(PDCurses C)`: declares the library project.
- Platform gate: `if(NOT WIN32) message(FATAL_ERROR ...)`.
- Warning suppression:
  - `-w` for many mainstream compilers.
  - `-woffall` for PathScale.
- `add_library(cmpdcurses STATIC ...)`: collects headers, common ACS mapping files, core `pdcurses/*.c` implementation files, and Windows console backend files under `wincon/`.
- `target_include_directories(cmpdcurses PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")`: exposes the root directory for includes like `<curses.h>` and `<curspriv.h>`.

## Control Flow
Configuration proceeds linearly:
1. Declare the project.
2. Abort immediately on non-Windows generators.
3. Append compiler-specific "disable warnings" flags.
4. Define the static library with an explicit vendored file list.
5. Export the source directory as a public include directory.

## Dependencies
- Requires a Windows C build environment.
- Depends on CMake compiler-ID detection.
- Source list pulls in PDCurses core plus Windows console backend implementation files.

## Integration Points
- The enclosing project links against `cmpdcurses` to obtain a curses-compatible terminal UI implementation on Windows.
- Public include propagation allows downstream code to include `curses.h`, `panel.h`, and other PDCurses headers directly.

## Risks
- Hard failure on non-Windows platforms means any cross-platform consumer must provide a different curses implementation elsewhere.
- Blanket warning suppression hides all diagnostics inside the vendored subtree, which is pragmatic for third-party code but reduces visibility into integration breakage.
- The source list is manual; missing new upstream files or stale removed files would cause build drift.

## Test/Build Signals
- The main build signal is binary: configuration succeeds only on Windows.
- Because the file list is explicit, compile failures quickly reveal missing backend dependencies or header incompatibilities.
- There is no test wiring here; validation is by successful library compilation and downstream link/use.
