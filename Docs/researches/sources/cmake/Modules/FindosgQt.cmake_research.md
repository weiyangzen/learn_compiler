# Research: sources/cmake/Modules/FindosgQt.cmake

## Purpose
This module finds the OpenSceneGraph `osgQt` integration library, exposing Qt-specific OSG support through the standard wrapper variables.

## Important APIs/Data Structures
- Result variables: `osgQt_FOUND`, `OSGQT_LIBRARY`, `OSGQT_LIBRARIES`, `OSGQT_INCLUDE_DIR`.
- Shared helper macros from `Findosg_functions.cmake`.
- Representative header probe `osgQt/GraphicsWindowQt`.

## Control Flow
The file follows the standard OSG wrapper flow: include the helper module, locate the `osgQt` header root, locate the `osgQt` library, then validate both with `find_package_handle_standard_args(osgQt ...)`.

## Dependencies
- `Findosg_functions.cmake`.
- `FindPackageHandleStandardArgs`.

## Integration Points
It is intended for `FindOpenSceneGraph COMPONENTS osgQt` but is also directly callable. Actual Qt dependency handling is outside this file and must be resolved elsewhere in the build.

## Risks
The module does not discover or validate Qt itself, so it can report `osgQt_FOUND` even though the broader consumer project has not yet found the matching Qt toolchain or ABI-compatible libraries.

## Test/Build Signals
Detection relies on the representative `osgQt/GraphicsWindowQt` header, a resolved `osgQt` library, and the final FPHSA pass.
