# Research: sources/cmake/Modules/FindosgUtil.cmake

## Purpose
This module finds the OpenSceneGraph `osgUtil` library, exposing it through legacy cache/result variables using the common OSG wrapper mechanism.

## Important APIs/Data Structures
- Result variables: `osgUtil_FOUND`, `OSGUTIL_LIBRARY`, `OSGUTIL_LIBRARIES`, `OSGUTIL_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgUtil/SceneView`.

## Control Flow
The module includes the shared helper file, probes for the `osgUtil` include path and library, and validates them through `find_package_handle_standard_args(osgUtil ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It is normally called by `FindOpenSceneGraph` when the `osgUtil` component is requested, but direct use is possible when only variable outputs are needed.

## Risks
This low-level wrapper intentionally omits imported target creation and transitive dependency expression. Consumers who bypass `FindOpenSceneGraph` must compose the rest of the OSG stack themselves.

## Test/Build Signals
Success depends on locating `osgUtil/SceneView`, resolving a compatible `osgUtil` library variant, and passing FPHSA.
