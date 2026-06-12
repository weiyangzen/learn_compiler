# Research: sources/cmake/Modules/FindosgFX.cmake

## Purpose
This module finds the OpenSceneGraph `osgFX` NodeKit library and include root using shared OSG discovery helpers.

## Important APIs/Data Structures
- Result variables: `osgFX_FOUND`, `OSGFX_LIBRARY`, `OSGFX_LIBRARIES`, `OSGFX_INCLUDE_DIR`.
- Helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgFX/BumpMapping`.

## Control Flow
The module includes the common OSG helper file, probes for `osgFX/BumpMapping`, searches the `osgFX` library, and validates both via `find_package_handle_standard_args(osgFX ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
Usually used under `FindOpenSceneGraph COMPONENTS osgFX`, but direct `find_package(osgFX)` is also supported for legacy variable-based flows.

## Risks
It assumes the representative header is a sufficient proxy for the component include tree and leaves all transitive dependency modeling to higher-level tooling.

## Test/Build Signals
Success is driven by the presence of the probed header and normalized library path, then confirmed by FPHSA.
