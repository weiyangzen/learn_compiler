# Research: sources/cmake/Tests/Cuda/NotEnabled/lib.cxx

## Purpose
This file belongs to the non-CUDA-language fixture that verifies CUDA target properties do not break pure C++ projects and implements a small helper used by a local test target.

## Important APIs/data structures
- Function `cxx_function()` is defined here.

## Control flow
- The implementation is shallow: `cxx_function()` contains the file-local behavior used by the test.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/NotEnabled/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `main.cxx`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Its behavior is observed indirectly by whether sibling targets configure, compile, and link successfully.
