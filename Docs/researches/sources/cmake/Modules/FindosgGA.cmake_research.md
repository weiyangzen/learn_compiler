# Research: sources/cmake/Modules/FindosgGA.cmake

## Purpose
This module finds the OpenSceneGraph `osgGA` library, which provides GUI abstraction and manipulators, through the shared OSG helper path.

## Important APIs/Data Structures
- Result variables: `osgGA_FOUND`, `OSGGA_LIBRARY`, `OSGGA_LIBRARIES`, `OSGGA_INCLUDE_DIR`.
- Helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgGA/FlightManipulator`.

## Control Flow
The file loads the shared helper module, locates the include root via `OSG_FIND_PATH(OSGGA ...)`, resolves release/debug library variants with `OSG_FIND_LIBRARY(OSGGA ...)`, and finalizes package state with `find_package_handle_standard_args(osgGA ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
Higher-level OpenSceneGraph discovery uses it as a component resolver. Direct consumers can use the resulting cache variables if they only need `osgGA`.

## Risks
This wrapper does not publish an imported target or encode dependent OSG libraries, so users must rely on `FindOpenSceneGraph` or their own linkage composition for full correctness.

## Test/Build Signals
Detection depends on finding `osgGA/FlightManipulator` and a library named `osgGA`, then passing FPHSA validation.
