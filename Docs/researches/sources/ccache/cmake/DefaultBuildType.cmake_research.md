# Research: sources/ccache/cmake/DefaultBuildType.cmake

## Purpose
This module sets a default single-config build type when none has been provided, choosing `Debug` for developer-mode builds and `Release` otherwise.

## Important APIs/Data Structures
- Inputs: `CMAKE_BUILD_TYPE`, `CMAKE_CONFIGURATION_TYPES`, `CCACHE_DEV_MODE`.
- Output/cache variable: `CMAKE_BUILD_TYPE`.
- It also registers GUI-visible allowed values on the cache entry.

## Control Flow
The module returns immediately for explicit or multi-config builds. Otherwise it forces `CMAKE_BUILD_TYPE` to `Debug` or `Release`, prints a status message, and records the standard set of selectable build-type strings.

## Dependencies
It depends on `CCACHE_DEV_MODE` already being defined elsewhere in the top-level configuration.

## Integration Points
- Influences warning defaults, sanitizer defaults, and optimization levels through later CMake modules.
- Particularly relevant for archive builds versus Git checkout builds.

## Risks
The allowed-value cache property omits the custom `CI` build type added in another module, so GUI hints are not perfectly synchronized. Force-setting the cache can also surprise users expecting an implicit toolchain default.

## Test/Build Signals
The printed `STATUS` line is the immediate signal. Downstream compiler flags reveal whether the selected default took effect.
