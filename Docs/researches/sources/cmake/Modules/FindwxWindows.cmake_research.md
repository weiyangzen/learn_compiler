# Research: sources/cmake/Modules/FindwxWindows.cmake

## Purpose
This deprecated module is the older predecessor to `FindwxWidgets.cmake`. It exists to support legacy `find_package(wxWindows)` usage and older wxWidgets naming/layout conventions, especially around monolithic Windows builds and shell-evaluated `wx-config` usage on Unix.

## Important APIs/data structures
- Result variables: `WXWINDOWS_FOUND`, `WXWINDOWS_LIBRARIES`, `CMAKE_WXWINDOWS_CXX_FLAGS`, `WXWINDOWS_INCLUDE_DIR`, `WXWINDOWS_LINK_DIRECTORIES`, `WXWINDOWS_DEFINITIONS`.
- Compatibility aliases: `CMAKE_WX_CAN_COMPILE`, `WXWINDOWS_LIBRARY`, `WXWINDOWS_INCLUDE_PATH`, `CMAKE_WX_CXX_FLAGS`.
- Configuration options: `WXWINDOWS_USE_MONOLITHIC`, `WXWINDOWS_USE_GL`, `WXWINDOWS_USE_SHARED_LIBS`, `WXWINDOWS_SET_DEFINITIONS`.
- Discovery inputs: `WXWINDOWS_ROOT_DIR`, `CMAKE_WXWINDOWS_WXCONFIG_EXECUTABLE`.

## Control flow
The module first decides whether to use a native Windows search path or a Unix-style `wx-config` search. In the Windows branch, it:
- Searches a fixed set of registry keys and install roots for `WXWINDOWS_ROOT_DIR`.
- Finds a large matrix of monolithic/shared/debug/OpenGL-related libraries.
- Optionally falls back to a hard-coded non-monolithic library list, which the file itself labels a hack.
- Chooses shared or static linkage, appends required system libraries, determines the `wx/setup.h` include directory, and populates `WXWINDOWS_INCLUDE_DIR`.

In the Unix branch, it:
- Locates `wx-config`.
- Builds the backquoted command strings that older CMake consumers expected.
- Executes `wx-config` to derive link directories for `rpath` use.
- Exposes the raw `wx-config` command substitution strings instead of fully parsed imported-target style usage requirements.

At the end, it declares success only if libraries were found and either include directories or compiler flags are available, then backfills deprecated compatibility variables.

## Dependencies
- External tools: `wx-config`, plus `sed` in the `-isystem` flag rewriting path.
- Windows-specific sources: registry lookups and hard-coded install directories.
- CMake commands: `find_path`, `find_library`, `find_program`, `execute_process`, `option`, `mark_as_advanced`, `separate_arguments`.

## Integration points
Older projects integrate this via `find_package(wxWindows)` or `include(Use_wxWindows)`. The module’s outputs are intended for manual insertion into compiler/linker flags rather than modern target-based linkage, so it mainly serves build systems written against pre-3.0 CMake patterns.

## Risks
- The file is explicitly deprecated and contains self-identified hacks, especially in the non-monolithic Windows path.
- Many library names are hard-coded to wx 2.4/2.6 era conventions and may miss newer layouts.
- The Unix branch returns shell command substitution strings, which is fragile and non-idiomatic in current CMake.
- The release-only shared-library branch appears to append debug variables in one path, which is a maintenance hazard.

## Test/build signals
The main signal is `WXWINDOWS_FOUND`. On Unix, a successful `wx-config` execution and extracted `-L` directories indicate the branch is functioning. On Windows, populated `WXWINDOWS_*_LIBRARY` variables and a found `wx/setup.h` directory are the key indicators. The module has no self-test target or verification routine.
