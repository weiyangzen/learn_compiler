# Research: sources/cmake/Tests/Cuda/MixedStandardLevels3/lib.cpp

## Purpose
This file belongs to the CUDA mixed standard levels3 fixture and implements a small helper used by a local test target.

## Important APIs/data structures
- Function `func()` is defined here.

## Control flow
- The implementation is shallow: `func()` contains the file-local behavior used by the test.
- Most outward flow is delegated to `mult_func()`.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/MixedStandardLevels1/CMakeLists.txt`, `sources/cmake/Tests/Cuda/MixedStandardLevels2/CMakeLists.txt`, `sources/cmake/Tests/Cuda/MixedStandardLevels3/CMakeLists.txt`, `sources/cmake/Tests/Cuda/MixedStandardLevels4/CMakeLists.txt`, `sources/cmake/Tests/Cuda/MixedStandardLevels5/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
