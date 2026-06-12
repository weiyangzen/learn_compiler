# Research: sources/cmake/Source/Modules/FindLibUUID.cmake

## Purpose
Finds a usable LibUUID implementation across Unix-like environments, including platform-specific DLL workarounds on MSYS and Cygwin.

## Important APIs/Data Structures
- Searches `LibUUID_LIBRARY` and `LibUUID_INCLUDE_DIR`.
- Publishes `LibUUID_FOUND`, `LibUUID_INCLUDE_DIRS`, and `LibUUID_LIBRARIES`.
- Defines imported target `LibUUID::LibUUID`.

## Control Flow
The module selects a search strategy based on `MSYS`, `CYGWIN`, or other platforms. On MSYS and Cygwin it deliberately prefers the runtime DLL over the import library because of noted symbol-import issues. It then finds `uuid/uuid.h`, runs `find_package_handle_standard_args(...)`, and publishes variables plus the imported target on success.

## Dependencies
- Includes `../../Modules/FindPackageHandleStandardArgs.cmake`.
- Depends on platform variables `MSYS`, `CYGWIN`, and `CMAKE_FIND_LIBRARY_SUFFIXES`.

## Integration Points
Called through `find_package(LibUUID)` by consumers that need UUID support with consistent target naming.

## Risks
The platform workaround is intentionally nonstandard and could become stale as MSYS/Cygwin packaging changes. The temporary suffix override on Cygwin is localized, but mistakes here would affect library discovery behavior.

## Test/Build Signals
The important build signal is successful linking on MSYS/Cygwin, not just discovery. Cross-platform CI should verify that the chosen library path actually exports the expected symbols.
