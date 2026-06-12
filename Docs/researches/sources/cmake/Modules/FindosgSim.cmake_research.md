# Research: sources/cmake/Modules/FindosgSim.cmake

## Purpose
This module finds the OpenSceneGraph `osgSim` NodeKit using the common OSG component-finder helpers.

## Important APIs/Data Structures
- Result variables: `osgSim_FOUND`, `OSGSIM_LIBRARY`, `OSGSIM_LIBRARIES`, `OSGSIM_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgSim/ImpostorSprite`.

## Control Flow
The file delegates include and library discovery to `OSG_FIND_PATH` and `OSG_FIND_LIBRARY`, parameterized with the `osgSim` component names, then calls `find_package_handle_standard_args(osgSim ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It supports both direct `find_package(osgSim)` and higher-level `FindOpenSceneGraph` component resolution.

## Risks
This module assumes the representative header and one library are enough to characterize the component. It does not expose any explicit relationship to other required OSG pieces.

## Test/Build Signals
`osgSim_FOUND` depends on resolving the `osgSim/ImpostorSprite` header path and a normalized `osgSim` library variable, then passing FPHSA.
