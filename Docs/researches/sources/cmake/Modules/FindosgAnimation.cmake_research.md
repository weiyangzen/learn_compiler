# Research: sources/cmake/Modules/FindosgAnimation.cmake

## Purpose
This module finds the OpenSceneGraph `osgAnimation` library as a direct component-level wrapper around shared OSG search helpers.

## Important APIs/Data Structures
- Result variables: `osgAnimation_FOUND`, `OSGANIMATION_LIBRARY`, `OSGANIMATION_LIBRARIES`, `OSGANIMATION_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgAnimation/Animation`.

## Control Flow
The file includes `Findosg_functions.cmake`, asks `OSG_FIND_PATH` to locate the include root containing `osgAnimation/Animation`, asks `OSG_FIND_LIBRARY` to resolve the `osgAnimation` library, and passes the results through `find_package_handle_standard_args(osgAnimation ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It is typically consumed indirectly via `FindOpenSceneGraph COMPONENTS osgAnimation`, but it can also be called directly when a project wants only this library’s variables.

## Risks
Like the other OSG wrappers, it models only header/library presence and leaves dependency composition to higher-level OpenSceneGraph logic. No imported target is created here.

## Test/Build Signals
Detection succeeds when the identifying header and normalized library variable are both present and FPHSA accepts them.
