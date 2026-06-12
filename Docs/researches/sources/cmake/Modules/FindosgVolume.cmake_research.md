# Research: sources/cmake/Modules/FindosgVolume.cmake

## Purpose
This module locates the OpenSceneGraph `osgVolume` NodeKit and exports the usual OSG component variables for direct or indirect consumption.

## Important APIs/Data Structures
- Result variables: `osgVolume_FOUND`, `OSGVOLUME_LIBRARY`, `OSGVOLUME_LIBRARIES`, `OSGVOLUME_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgVolume/Volume`.

## Control Flow
The module includes the shared OSG helper file, probes for the `osgVolume` header root, resolves the library, and validates the results via `find_package_handle_standard_args(osgVolume ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
This is a component backend for `FindOpenSceneGraph` and also supports direct `find_package(osgVolume)` when a project wants only the raw variables.

## Risks
The wrapper is intentionally minimal and does not publish imported targets or transitive dependency edges. Its success criteria are strictly artifact presence, not broader runtime viability.

## Test/Build Signals
Successful lookup of `osgVolume/Volume` and the `osgVolume` library, followed by FPHSA validation, determines `osgVolume_FOUND`.
