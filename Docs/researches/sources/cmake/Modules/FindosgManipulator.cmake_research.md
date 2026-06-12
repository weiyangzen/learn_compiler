# Research: sources/cmake/Modules/FindosgManipulator.cmake

## Purpose
This module finds the OpenSceneGraph `osgManipulator` NodeKit via the shared OSG component wrapper pattern.

## Important APIs/Data Structures
- Result variables: `osgManipulator_FOUND`, `OSGMANIPULATOR_LIBRARY`, `OSGMANIPULATOR_LIBRARIES`, `OSGMANIPULATOR_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgManipulator/TrackballDragger`.

## Control Flow
The module delegates path and library lookup to the helper functions, using the manipulator-specific header and library names, then invokes `find_package_handle_standard_args(osgManipulator ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It is typically a component dependency under `FindOpenSceneGraph`, but can be called directly in projects that manage OSG linkage manually.

## Risks
Because it is a minimal wrapper, it does not encode any dependency on core `osg` or OpenThreads even though real consumers typically need those indirectly.

## Test/Build Signals
Successful detection requires both the probed header and a resolved `osgManipulator` library, as checked by FPHSA.
