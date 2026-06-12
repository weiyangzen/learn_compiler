# Research: sources/cmake/Modules/FindosgViewer.cmake

## Purpose
This module finds the OpenSceneGraph `osgViewer` library, following the same wrapper pattern used for the rest of the OSG component finders.

## Important APIs/Data Structures
- Result variables: `osgViewer_FOUND`, `OSGVIEWER_LIBRARY`, `OSGVIEWER_LIBRARIES`, `OSGVIEWER_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgViewer/Viewer`.

## Control Flow
The implementation includes `Findosg_functions.cmake`, locates the viewer include root and library, and then uses `find_package_handle_standard_args(osgViewer ...)` to produce the final package state.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It is frequently the modern substitute for deprecated viewer-related components such as `osgProducer`, and it is typically requested through `FindOpenSceneGraph COMPONENTS osgViewer`.

## Risks
As a thin wrapper, it does not validate the rest of the OSG viewer stack or associated windowing dependencies. Users bypassing the higher-level module must manage those separately.

## Test/Build Signals
The main signals are successful discovery of `osgViewer/Viewer`, a usable `osgViewer` library path, and FPHSA acceptance.
