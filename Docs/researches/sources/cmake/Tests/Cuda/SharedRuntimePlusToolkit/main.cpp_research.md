# Research: sources/cmake/Tests/Cuda/SharedRuntimePlusToolkit/main.cpp

## Purpose
This file belongs to the CUDA toolkit/runtime fixture for shared cudart plus shared and static toolkit libraries and acts as an executable-side probe that returns success only when the expected build or runtime condition holds.

## Important APIs/data structures
- Preprocessor macro `IMPORT`.
- Preprocessor macro `IMPORT`.
- Function `static_version()` is defined here.
- Function `mixed_version()` is defined here.
- Function `main()` is defined here.

## Control flow
- `main()` executes a straight-line validation path through `__declspec()`, `shared_version()` before returning a pass/fail status.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ConfigSources/CMakeLists.txt`, `sources/cmake/Tests/Cuda/Complex/CMakeLists.txt`, `sources/cmake/Tests/Cuda/IncludePathNoToolkit/CMakeLists.txt`, `sources/cmake/Tests/Cuda/ObjectLibrary/CMakeLists.txt`, `sources/cmake/Tests/Cuda/SeparableCompCXXOnly/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `curand.cpp`, `mixed.cpp`, `nppif.cpp`, `shared.cpp`, which together define the fixture behavior.

## Risks
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
