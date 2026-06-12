# Research: sources/cmake/Modules/FindosgParticle.cmake

## Purpose
This module locates the OpenSceneGraph `osgParticle` NodeKit library and its headers through the common OSG search helper functions.

## Important APIs/Data Structures
- Result variables: `osgParticle_FOUND`, `OSGPARTICLE_LIBRARY`, `OSGPARTICLE_LIBRARIES`, `OSGPARTICLE_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgParticle/FireEffect`.

## Control Flow
The module includes the helper file, searches for the `osgParticle/FireEffect` header path, resolves the `osgParticle` library with release/debug normalization, and validates the pair with `find_package_handle_standard_args(osgParticle ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
Most users encounter it indirectly as an OpenSceneGraph component finder. Direct invocation remains available for legacy usage.

## Risks
This module carries no imported target or transitive dependency model. It assumes one representative header is enough to validate the component’s include tree.

## Test/Build Signals
The package is considered found when the representative header and a normalized library location both exist and FPHSA accepts them.
