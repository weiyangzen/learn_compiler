# Research: sources/cmake/Tests/Cuda/SharedRuntimePlusToolkit/curand.cpp

## Purpose
This file belongs to the CUDA toolkit/runtime fixture for shared cudart plus shared and static toolkit libraries and implements a small helper used by a local test target.

## Important APIs/data structures
- Preprocessor macro `EXPORT`.
- Preprocessor macro `EXPORT`.
- Preprocessor macro `CUDA_CALL`.
- Preprocessor macro `CURAND_CALL`.
- Function `curand_main()` is defined here.
- Header dependency `cuda.h` shapes the available ABI or constants.
- Header dependency `curand.h` shapes the available ABI or constants.
- Header dependency `stdio.h` shapes the available ABI or constants.
- Header dependency `stdlib.h` shapes the available ABI or constants.

## Control flow
- The implementation is shallow: `curand_main()` contains the file-local behavior used by the test.
- Most outward flow is delegated to `__declspec()`, `CUDA_CALL()`, `printf()`, `CURAND_CALL()`, `calloc()`, `cudaMalloc()`.

## Dependencies
- Includes `cuda.h`.
- Includes `curand.h`.
- Includes `stdio.h`.
- Includes `stdlib.h`.
- Relies on CUDA toolkit headers and/or runtime libraries exposed by the local CMake target.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/SharedRuntimePlusToolkit/CMakeLists.txt`, `sources/cmake/Tests/Cuda/StaticRuntimePlusToolkit/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `main.cpp`, `mixed.cpp`, `nppif.cpp`, `shared.cpp`, which together define the fixture behavior.

## Risks
- Runtime success depends on a working CUDA installation and the expected optional toolkit component being present.
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Emits diagnostics directly to stdout/stderr when a check fails.
