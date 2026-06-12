# Research: sources/cmake/Modules/Findosg.cmake

## Purpose
This module finds the core OpenSceneGraph `osg` library and its headers. It is primarily a thin wrapper used by the broader `FindOpenSceneGraph` flow, but it can also be invoked directly.

## Important APIs/Data Structures
- Result variables: `osg_FOUND`, `OSG_LIBRARY`, `OSG_LIBRARIES`, `OSG_INCLUDE_DIR`.
- Helper macros imported from `Findosg_functions.cmake`: `OSG_FIND_PATH` and `OSG_FIND_LIBRARY`.
- Final package gate `find_package_handle_standard_args(osg ...)`.

## Control Flow
The module includes `Findosg_functions.cmake`, probes for the header `osg/PositionAttitudeTransform`, then searches for the `osg` library with release/debug normalization handled in the shared helper. It finishes by running FPHSA against `OSG_LIBRARY` and `OSG_INCLUDE_DIR`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.
- Indirectly `SelectLibraryConfigurations.cmake` through the helper module.

## Integration Points
`FindOpenSceneGraph` uses this module as the core package probe. Direct consumers can call `find_package(osg)` and then link via the exported variable lists or wrap them in their own target.

## Risks
The module does not create imported targets itself and relies fully on shared helper behavior for path conventions and release/debug collapsing. Environment-variable hints dominate discovery, so nonstandard installs outside those patterns may be missed.

## Test/Build Signals
Successful resolution of the representative header and at least one library configuration is the main build signal. FPHSA determines `osg_FOUND`.
