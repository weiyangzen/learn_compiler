# Research: sources/cmake/Modules/FindOpenThreads.cmake

## Purpose
`FindOpenThreads.cmake` locates the standalone OpenThreads threading library and its headers, primarily for OpenSceneGraph-related consumers.

## Important APIs/data structures
- Public entrypoint: `find_package(OpenThreads)`.
- Result variables: `OpenThreads_FOUND`, `OPENTHREADS_LIBRARY`.
- Cache/input variables: `OPENTHREADS_INCLUDE_DIR`, `OPENTHREADS_DIR`.
- Internal split vars: `OPENTHREADS_LIBRARY_RELEASE`, `OPENTHREADS_LIBRARY_DEBUG`.

## Control flow
The module uses `find_path()` to search for `OpenThreads/Thread` and `find_library()` twice to search for release and debug library names, consulting environment variables like `OPENTHREADS_DIR`, `OSG_DIR`, `OSGDIR`, `OpenThreads_ROOT`, and `OSG_ROOT`. `SelectLibraryConfigurations.cmake` collapses release/debug results into `OPENTHREADS_LIBRARY`, then `find_package_handle_standard_args()` validates the effective library plus include directory.

## Dependencies
- `SelectLibraryConfigurations.cmake`.
- `FindPackageHandleStandardArgs.cmake`.
- Environment conventions shared with OpenSceneGraph packaging.

## Integration points
- `FindOpenSceneGraph.cmake` treats this module as an implied dependency.
- Consumers typically create their own interface target around `OPENTHREADS_LIBRARY` and `OPENTHREADS_INCLUDE_DIR`.

## Risks
- The module does not define an imported target, so consumers must wrap raw vars themselves.
- Search paths are narrow and tailored to OSG/OpenThreads installation conventions.
- Only a small fixed set of library names is recognized.

## Test/build signals
- Successful include and release/debug library discovery are the primary signals.
- `select_library_configurations()` indicates multi-config awareness.
- Final package usability is determined by `find_package_handle_standard_args(OpenThreads ...)`.
