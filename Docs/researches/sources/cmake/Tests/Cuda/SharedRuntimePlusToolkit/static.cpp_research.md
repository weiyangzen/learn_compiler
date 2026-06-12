# Research: sources/cmake/Tests/Cuda/SharedRuntimePlusToolkit/static.cpp

## Purpose
This file belongs to the CUDA toolkit/runtime fixture for shared cudart plus shared and static toolkit libraries and implements a small helper used by a local test target.

## Important APIs/data structures
- Preprocessor macro `IMPORT`.
- Preprocessor macro `EXPORT`.
- Preprocessor macro `IMPORT`.
- Preprocessor macro `EXPORT`.
- Function `static_version()` is defined here.

## Control flow
- The implementation is shallow: `static_version()` contains the file-local behavior used by the test.
- Most outward flow is delegated to `__declspec()`, `curand_main()`, `nppif_main()`.

## Dependencies
- Relies on CUDA toolkit headers and/or runtime libraries exposed by the local CMake target.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/ObjectLibrary/CMakeLists.txt`, `sources/cmake/Tests/Cuda/SharedRuntimePlusToolkit/CMakeLists.txt`, `sources/cmake/Tests/Cuda/StaticRuntimePlusToolkit/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `curand.cpp`, `main.cpp`, `mixed.cpp`, `nppif.cpp`, which together define the fixture behavior.

## Risks
- Runtime success depends on a working CUDA installation and the expected optional toolkit component being present.
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
