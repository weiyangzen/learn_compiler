# Research: sources/cmake/Modules/FindosgIntrospection.cmake

## Purpose
This module locates the legacy OpenSceneGraph `osgIntrospection` component, which the file itself documents as removed starting with OpenSceneGraph 3.0.

## Important APIs/Data Structures
- Result variables: `osgIntrospection_FOUND`, `OSGINTROSPECTION_LIBRARY`, `OSGINTROSPECTION_LIBRARIES`, `OSGINTROSPECTION_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgIntrospection/Reflection`.

## Control Flow
Despite the deprecation note, the module still performs normal wrapper behavior: include the shared helper, search for the identifying header and `osgIntrospection` library, then run `find_package_handle_standard_args(osgIntrospection ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It exists mostly for backward compatibility and to let `FindOpenSceneGraph` satisfy historical component requests on older installations.

## Risks
The documented removal of the component means modern systems will often fail to resolve it, and that failure is expected rather than exceptional. Consumers requesting it on new OSG versions risk brittle configuration logic.

## Test/Build Signals
The package succeeds only if both the legacy header and library are still installed. FPHSA provides the final `osgIntrospection_FOUND` result.
