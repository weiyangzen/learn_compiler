# Research: sources/cmake/Tests/Cuda/ObjectLibrary/static.cpp

## Purpose
This file belongs to the mixed object-library fixture that merges C++ and CUDA object files into an executable and implements a small helper used by a local test target.

## Important APIs/data structures
- Function `cpp_sq_func()` is defined here.

## Control flow
- The implementation is shallow: `cpp_sq_func()` contains the file-local behavior used by the test.
- Most outward flow is delegated to `file1_sq_func()`.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/ObjectLibrary/CMakeLists.txt`, `sources/cmake/Tests/Cuda/SharedRuntimePlusToolkit/CMakeLists.txt`, `sources/cmake/Tests/Cuda/StaticRuntimePlusToolkit/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `main.cpp`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
