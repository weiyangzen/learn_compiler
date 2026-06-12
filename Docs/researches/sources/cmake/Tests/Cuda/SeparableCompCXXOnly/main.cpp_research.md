# Research: sources/cmake/Tests/Cuda/SeparableCompCXXOnly/main.cpp

## Purpose
This file belongs to the separable-compilation fixture that enables CUDA device-link setup even when the target source is only C++ and acts as an executable-side probe that returns success only when the expected build or runtime condition holds.

## Important APIs/data structures
- Function `main()` is defined here.

## Control flow
- `main()` performs a minimal return-value check with no deeper control tree.

## Dependencies
- Depends mainly on the sibling target wiring described by the local `CMakeLists.txt`.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ConfigSources/CMakeLists.txt`, `sources/cmake/Tests/Cuda/Complex/CMakeLists.txt`, `sources/cmake/Tests/Cuda/IncludePathNoToolkit/CMakeLists.txt`, `sources/cmake/Tests/Cuda/ObjectLibrary/CMakeLists.txt`, `sources/cmake/Tests/Cuda/SeparableCompCXXOnly/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, which together define the fixture behavior.

## Risks
- The file is intentionally tiny, so the main risk is accidental breakage of the surrounding build wiring rather than complex internal state.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
