# Research: sources/cmake/Modules/FindosgWidget.cmake

## Purpose
This module is a thin `find_package()` helper for the OpenSceneGraph `osgWidget` NodeKit. It is meant to be used directly only in niche cases; the file header explicitly positions it as an internal helper normally reached through `FindOpenSceneGraph`.

## Important APIs/data structures
- `include(${CMAKE_CURRENT_LIST_DIR}/Findosg_functions.cmake)`: imports the shared OSG search helpers.
- `OSG_FIND_PATH(OSGWIDGET osgWidget/Widget)`: searches for the include directory containing `osgWidget/Widget`.
- `OSG_FIND_LIBRARY(OSGWIDGET osgWidget)`: searches for release/debug `osgWidget` libraries and consolidates them.
- `find_package_handle_standard_args(osgWidget DEFAULT_MSG OSGWIDGET_LIBRARY OSGWIDGET_INCLUDE_DIR)`: computes `osgWidget_FOUND`.
- Output variables: `OSGWIDGET_INCLUDE_DIR`, `OSGWIDGET_LIBRARY`, `OSGWIDGET_LIBRARIES`, `osgWidget_FOUND`.

## Control flow
The module has a straight-line flow. It loads helper functions, resolves headers, resolves libraries, and then delegates success/failure handling to `FindPackageHandleStandardArgs`. There is no platform-specific branching in this file; platform sensitivity is inherited from the CMake `find_*` commands and the shared helper module.

## Dependencies
- Internal: [`sources/cmake/Modules/Findosg_functions.cmake`](/home/sansha-2/Github/learn_compiler/sources/cmake/Modules/Findosg_functions.cmake:1).
- CMake built-ins: `find_path`, `find_library`, `include`.
- CMake module: `FindPackageHandleStandardArgs`.
- External environment hints: `OSGWIDGET_DIR`, `OSG_DIR`, `OSGDIR`, `OSG_ROOT` via the helper implementation.

## Integration points
Projects consume this through `find_package(osgWidget)` or indirectly via `find_package(OpenSceneGraph COMPONENTS osgWidget)`. The module exposes only variables, not imported targets, so downstream projects either use the raw variables or wrap them in their own imported/interface target.

## Risks
- The module assumes the classic OSG layout and naming scheme; custom packaging layouts may not be found.
- It relies on helper-provided environment variables rather than package config files, so detection quality is lower than modern config-package workflows.
- No imported target means downstream usage requirements can be inconsistently reassembled.

## Test/build signals
The main build signal is whether `find_package_handle_standard_args()` marks `osgWidget_FOUND` true. Successful runs populate both include and library variables; failures leave standard `*-NOTFOUND` cache entries. There is no self-test logic in this file.
