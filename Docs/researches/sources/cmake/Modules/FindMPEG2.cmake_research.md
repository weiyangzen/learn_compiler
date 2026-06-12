# Research: sources/cmake/Modules/FindMPEG2.cmake

## Purpose
`FindMPEG2.cmake` locates the `libmpeg2` library and optionally augments its link set with SDL when the native build appears to require it.

## Important APIs/Data Structures
The important outputs are `MPEG2_FOUND`, `MPEG2_INCLUDE_DIR`, `MPEG2_mpeg2_LIBRARY`, `MPEG2_vo_LIBRARY`, and `MPEG2_LIBRARIES`. Like `FindMPEG.cmake`, it relies on raw variables rather than defining an imported target itself.

## Control Flow
The module searches for the main `mpeg2` headers, the `mpeg2` library, and the optional `vo` library. `find_package_handle_standard_args()` requires the core library and include directory. If those are present, the module initializes `MPEG2_LIBRARIES` with the core library, appends `vo` when available, and then performs a secondary `find_package(SDL)`. When SDL is found, its `SDL_LIBRARY` is appended to the MPEG2 link list on the assumption that some libmpeg2 builds expose that dependency.

## Dependencies
It depends on `FindPackageHandleStandardArgs.cmake` and conditionally on `FindSDL.cmake`. The SDL addition is opportunistic rather than mandatory.

## Integration Points
This module is effectively the safer sibling of `FindMPEG.cmake` because it at least models the optional SDL dependency. Downstream code still typically wraps the resulting variables into its own target abstraction.

## Risks
The SDL dependency is inferred heuristically, not proven by a compile or link test, so it can both help and over-link depending on the installed package. The module documentation describes an imported-target usage pattern that the file itself does not implement. As with `FindMPEG.cmake`, no ABI validation is performed.

## Test/Build Signals
The base success signal is the presence of the header and `mpeg2` library. Additional signals are discovery of `MPEG2_vo_LIBRARY` and optional augmentation with `SDL_LIBRARY`, which indicates the module found a potentially relevant transitive dependency.
