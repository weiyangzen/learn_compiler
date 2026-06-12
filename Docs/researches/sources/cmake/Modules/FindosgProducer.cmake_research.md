# Research: sources/cmake/Modules/FindosgProducer.cmake

## Purpose
This module locates the legacy OpenSceneGraph `osgProducer` utility library, which the documentation notes was removed very early from the main toolkit and effectively superseded by `osgViewer`.

## Important APIs/Data Structures
- Result variables: `osgProducer_FOUND`, `OSGPRODUCER_LIBRARY`, `OSGPRODUCER_LIBRARIES`, `OSGPRODUCER_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgProducer/OsgSceneHandler`.

## Control Flow
The implementation remains the standard OSG wrapper pattern: include the helper module, probe for the legacy header, search for the `osgProducer` library, and run `find_package_handle_standard_args(osgProducer ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
This module exists mainly for backward compatibility with older OpenSceneGraph layouts or separate Producer-derived installs referenced from legacy build logic.

## Risks
Modern OSG installations are unlikely to provide this component, so failure is common and expected. The note about a separate `FindProducer` path means consumers may be asking for the wrong package family entirely.

## Test/Build Signals
The main signals are whether the historical header and library still exist in the searched prefixes and whether FPHSA can validate both.
