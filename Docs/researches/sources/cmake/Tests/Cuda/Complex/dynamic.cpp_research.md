# Research: sources/cmake/Tests/Cuda/Complex/dynamic.cpp

## Purpose
This file belongs to the mixed C++/CUDA linking fixture that chains shared, static, and separable-compilation targets together and implements a small helper used by a local test target.

## Important APIs/data structures
- Preprocessor macro `EXPORT`.
- Preprocessor macro `EXPORT`.
- Function `dynamic_base_func()` is defined here.

## Control flow
- The implementation is shallow: `dynamic_base_func()` contains the file-local behavior used by the test.
- Most outward flow is delegated to `__declspec()`.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/Complex/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `file1.h`, `file2.h`, `main.cpp`, `mixed.cpp`, which together define the fixture behavior.

## Risks
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
