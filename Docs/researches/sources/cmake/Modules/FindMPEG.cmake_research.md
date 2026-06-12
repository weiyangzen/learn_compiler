# Research: sources/cmake/Modules/FindMPEG.cmake

## Purpose
`FindMPEG.cmake` is a minimal finder for the `libmpeg2` stack. It predates modern imported-target patterns and is functionally close to `FindMPEG2.cmake`, but with less dependency handling.

## Important APIs/Data Structures
Its main variables are `MPEG_FOUND`, `MPEG_INCLUDE_DIR`, `MPEG_mpeg2_LIBRARY`, `MPEG_vo_LIBRARY`, and `MPEG_LIBRARIES`. It relies entirely on raw path variables rather than defining a built-in imported target.

## Control Flow
The module searches for `mpeg2.h` or related include layouts, then finds the `mpeg2` and optional `vo` libraries. `find_package_handle_standard_args()` validates the core pair `MPEG_mpeg2_LIBRARY` plus `MPEG_INCLUDE_DIR`. If the package is found, it seeds `MPEG_LIBRARIES` with the core `mpeg2` library and then tries to append the optional `vo` library.

## Dependencies
It depends on `FindPackageHandleStandardArgs.cmake` only. Unlike `FindMPEG2.cmake`, it does not attempt to locate SDL or any other auxiliary dependency.

## Integration Points
Projects using this module usually create their own interface target around `MPEG_LIBRARIES` and `MPEG_INCLUDE_DIR`. The documentation itself shows that pattern instead of the module implementing it.

## Risks
There is a likely bug in the success path: the optional `vo` library is appended to `MPEG2_LIBRARIES` instead of `MPEG_LIBRARIES`. That means consumers of `MPEG_LIBRARIES` may silently miss `vo` even when it was found. More broadly, the module does no compile or link validation and offers no modern target abstraction.

## Test/Build Signals
The package is considered usable when the header and core `mpeg2` library are both present. Discovery of `MPEG_vo_LIBRARY` is an additional signal, but due to the variable-name bug it may not propagate into the effective link list.
