# Research: sources/cmake/Modules/FindosgTerrain.cmake

## Purpose
This module finds the OpenSceneGraph `osgTerrain` NodeKit and exposes its include directory and library variables through the shared OSG wrapper pattern.

## Important APIs/Data Structures
- Result variables: `osgTerrain_FOUND`, `OSGTERRAIN_LIBRARY`, `OSGTERRAIN_LIBRARIES`, `OSGTERRAIN_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgTerrain/Terrain`.

## Control Flow
The module includes the OSG helper file, probes for the terrain header root, resolves the `osgTerrain` library, and sends those variables through `find_package_handle_standard_args(osgTerrain ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It is generally used through `FindOpenSceneGraph COMPONENTS osgTerrain`, though legacy direct consumption remains possible.

## Risks
The wrapper does not encode dependency ordering, ABI compatibility, or imported target metadata, so consumers are expected to rely on higher-level OpenSceneGraph orchestration for complete linkage.

## Test/Build Signals
Successful detection comes from the presence of `osgTerrain/Terrain`, a resolved terrain library, and FPHSA validation.
