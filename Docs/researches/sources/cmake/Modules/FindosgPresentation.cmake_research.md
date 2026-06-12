# Research: sources/cmake/Modules/FindosgPresentation.cmake

## Purpose
This module finds the OpenSceneGraph `osgPresentation` NodeKit, documented here as available since OSG 3.0.0, using the shared OSG search conventions.

## Important APIs/Data Structures
- Result variables: `osgPresentation_FOUND`, `OSGPRESENTATION_LIBRARY`, `OSGPRESENTATION_LIBRARIES`, `OSGPRESENTATION_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgPresentation/SlideEventHandler`.

## Control Flow
The file includes `Findosg_functions.cmake`, locates the header root with `OSG_FIND_PATH`, locates release/debug library variants with `OSG_FIND_LIBRARY`, and validates the results through `find_package_handle_standard_args(osgPresentation ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It plugs into `FindOpenSceneGraph` component resolution and also supports standalone variable-based discovery for `osgPresentation`.

## Risks
The module is still only a wrapper, so it cannot reason about whether the broader OSG installation version is new enough beyond the simple presence of the component artifacts.

## Test/Build Signals
Build detection is driven by header and library presence for `osgPresentation`, then confirmed by FPHSA.
