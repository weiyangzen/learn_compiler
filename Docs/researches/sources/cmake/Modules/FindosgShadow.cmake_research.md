# Research: sources/cmake/Modules/FindosgShadow.cmake

## Purpose
This module locates the OpenSceneGraph `osgShadow` NodeKit and presents it through the standard OSG component variable set.

## Important APIs/Data Structures
- Result variables: `osgShadow_FOUND`, `OSGSHADOW_LIBRARY`, `OSGSHADOW_LIBRARIES`, `OSGSHADOW_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgShadow/ShadowTexture`.

## Control Flow
The implementation includes the common helper file, probes for the `osgShadow` include root and library, and validates the results via `find_package_handle_standard_args(osgShadow ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
This module is typically a component backend for `FindOpenSceneGraph`, but direct use is supported for variable-based consumers.

## Risks
As with the other wrappers, this file contains no imported target creation or transitive dependency expression, so it is best viewed as a low-level probe rather than a complete package abstraction.

## Test/Build Signals
The relevant signals are successful header and library resolution for `osgShadow`, followed by FPHSA success.
