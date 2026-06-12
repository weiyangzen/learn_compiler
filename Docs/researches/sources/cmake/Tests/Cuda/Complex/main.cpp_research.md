# Research: sources/cmake/Tests/Cuda/Complex/main.cpp

## Purpose
This file belongs to the mixed C++/CUDA linking fixture that chains shared, static, and separable-compilation targets together and acts as an executable-side probe that returns success only when the expected build or runtime condition holds.

## Important APIs/data structures
- Preprocessor macro `IMPORT`.
- Preprocessor macro `IMPORT`.
- Function `main()` is defined here.
- Header dependency `file1.h` shapes the available ABI or constants.
- Header dependency `file2.h` shapes the available ABI or constants.

## Control flow
- `main()` executes a straight-line validation path through `__declspec()`, `choose_cuda_device()`, `call_cuda_seperable_code()`, `mixed_launch_kernel()` before returning a pass/fail status.

## Dependencies
- Includes `file1.h`.
- Includes `file2.h`.
- Relies on CUDA toolkit headers and/or runtime libraries exposed by the local CMake target.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/ConfigSources/CMakeLists.txt`, `sources/cmake/Tests/Cuda/Complex/CMakeLists.txt`, `sources/cmake/Tests/Cuda/IncludePathNoToolkit/CMakeLists.txt`, `sources/cmake/Tests/Cuda/ObjectLibrary/CMakeLists.txt`, `sources/cmake/Tests/Cuda/SeparableCompCXXOnly/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, `dynamic.cpp`, `file1.h`, `file2.h`, `mixed.cpp`, which together define the fixture behavior.

## Risks
- The file carries platform-specific import/export or Windows API paths that can diverge across toolchains.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
