# Research: sources/cmake/Modules/FindOpenSceneGraph.cmake

## Purpose
`FindOpenSceneGraph.cmake` orchestrates discovery of the OpenSceneGraph ecosystem by resolving the core `osg` library, mandatory `OpenThreads`, and optional OSG component libraries. It aggregates include directories and link libraries across those submodules and reports a unified `OpenSceneGraph_FOUND` result.

## Important APIs/data structures
- Public entrypoint: `find_package(OpenSceneGraph [<version>] [COMPONENTS ...])`.
- Result variables: `OpenSceneGraph_FOUND`, `OpenSceneGraph_VERSION`, `OPENSCENEGRAPH_INCLUDE_DIRS`, `OPENSCENEGRAPH_LIBRARIES`.
- Inputs/hints: `OpenSceneGraph_DEBUG`, `OpenSceneGraph_MARK_AS_ADVANCED`, `OSG_DIR`, `OSGDIR`, `OSG_ROOT`, per-component `<COMPONENT>_DIR`.
- Internal data:
  - `_osg_modules_to_process`: deduplicated component list plus implied `osg` and `OpenThreads`.
  - `_osg_component_founds`: list of `<COMP>_FOUND` variables when top-level `REQUIRED` is active.
- Helper module: `Findosg_functions.cmake`.

## Control flow
The module loads `Findosg_functions.cmake`, expands requested components, and always appends `osg` and `OpenThreads` because they are implicit requirements. It then uses `OSG_FIND_PATH(OSG osg/Version)` to locate the core include directory and parses `osg/Version` (or framework header variants) to derive major/minor/patch values. It supports both older `OSG_VERSION_*` defines and newer `OPENSCENEGRAPH_*_VERSION` defines.

Next it iterates over `_osg_modules_to_process` and calls `find_package()` separately for each module name. For each found component, it appends `${<UPPER>_INCLUDE_DIR}` and `${<UPPER>_LIBRARIES}` into aggregate lists. If `OpenSceneGraph_MARK_AS_ADVANCED` is enabled, it forwards that marking through helper macros.

Finally, it removes duplicate include entries and calls `find_package_handle_standard_args()` using the aggregate include/library variables plus component `_FOUND` variables when appropriate. On success it aliases `OPENSCENEGRAPH_INCLUDE_DIRS` to the aggregated include list.

## Dependencies
- `Findosg_functions.cmake`.
- Many component-specific helper find modules such as `Findosg.cmake`, `FindosgDB.cmake`, `FindosgUtil.cmake`, and `FindOpenThreads.cmake`.
- `FindPackageHandleStandardArgs.cmake`.

## Integration points
- This module is a coordinator rather than the source of low-level detection logic; it depends on the per-component OSG modules for actual filesystem probing.
- Consumers can treat `OPENSCENEGRAPH_LIBRARIES` and `OPENSCENEGRAPH_INCLUDE_DIRS` as a flattened package view.
- Debug output is available through `OpenSceneGraph_DEBUG`, which is useful when component discovery fails.

## Risks
- It assumes sub-find-modules export variables in the exact uppercase naming convention (`<MODULE>_FOUND`, `<MODULE>_INCLUDE_DIR`, `<MODULE>_LIBRARIES`).
- `find_package(${_osg_module})` uses module names as dynamic inputs, so behavior depends heavily on helper module availability.
- The top-level module does not create an imported target itself; the docs show one being created manually by consumers.
- Version detection fails softly with a warning if the header macro layout changes.

## Test/build signals
- Presence of `osg/Version` is the initial version/build signal.
- Successful nested `find_package()` calls for each requested component are the main dependency-resolution signals.
- Debug messages under `OpenSceneGraph_DEBUG` expose component list, include dir, version, and per-component invocation flow.
- `find_package_handle_standard_args()` combines library/include presence and component-specific `_FOUND` state into the final package result.
