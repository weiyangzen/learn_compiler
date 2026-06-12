# Research: sources/cmake/Modules/FindosgDB.cmake

## Purpose
This module locates the OpenSceneGraph `osgDB` library and matching headers, exposing them through legacy-style variables.

## Important APIs/Data Structures
- Result variables: `osgDB_FOUND`, `OSGDB_LIBRARY`, `OSGDB_LIBRARIES`, `OSGDB_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgDB/DatabasePager`.

## Control Flow
The module delegates include lookup and library lookup to `OSG_FIND_PATH` and `OSG_FIND_LIBRARY`, then validates the results through `find_package_handle_standard_args(osgDB ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It feeds `FindOpenSceneGraph` component resolution and can be used directly by projects that only need explicit `osgDB` discovery variables.

## Risks
This is a wrapper-only module with no awareness of transitive OSG dependencies or imported targets. Its correctness depends on the shared helper’s environment-based search strategy.

## Test/Build Signals
The main signals are successful discovery of `osgDB/DatabasePager` and a usable `osgDB` library variant, followed by FPHSA success.
