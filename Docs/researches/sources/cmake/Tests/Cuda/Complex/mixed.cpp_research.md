# Research: sources/cmake/Tests/Cuda/Complex/mixed.cpp

## Purpose
This file belongs to the mixed C++/CUDA linking fixture that chains shared, static, and separable-compilation targets together and implements a small helper used by a local test target.

## Important APIs/data structures
- Preprocessor macro `EXPORT`.
- Preprocessor macro `IMPORT`.
- Preprocessor macro `EXPORT`.
- Preprocessor macro `IMPORT`.
- Function `dynamic_final_func()` is defined here.
- Function `call_cuda_seperable_code()` is defined here.

## Control flow
- The implementation is shallow: `dynamic_final_func()`, `call_cuda_seperable_code()` contains the file-local behavior used by the test.
- Most outward flow is delegated to `__declspec()`, `dynamic_base_func()`, `cuda_dynamic_host_func()`, `file3_launch_kernel()`.

## Dependencies
- Relies on CUDA toolkit headers and/or runtime libraries exposed by the local CMake target.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/Complex/CMakeLists.txt`, `sources/cmake/Tests/Cuda/SharedRuntimePlusToolkit/CMakeLists.txt`, `sources/cmake/Tests/Cuda/StaticRuntimePlusToolkit/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `dynamic.cpp`, `file1.h`, `file2.h`, `main.cpp`, which together define the fixture behavior.

## Risks
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
