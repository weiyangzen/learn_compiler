# Research: sources/cmake/Tests/Cuda/Sanitizer/test_sanitizer.cpp

## Purpose
This file belongs to the CUDA sanitizer fixture that exercises the imported sanitizer toolkit target and acts as an executable-side probe that returns success only when the expected build or runtime condition holds.

## Important APIs/data structures
- Preprocessor macro `SANITIZER_TRY`.
- Preprocessor macro `CUDA_TRY`.
- Function `sanitizer_callback()` is defined here.
- Function `main()` is defined here.
- Header dependency `iostream` shapes the available ABI or constants.
- Header dependency `cuda_runtime.h` shapes the available ABI or constants.
- Header dependency `sanitizer.h` shapes the available ABI or constants.
- Header dependency `stddef.h` shapes the available ABI or constants.

## Control flow
- `main()` executes a straight-line validation path through `SANITIZER_TRY()`, `sanitizerGetResultString()`, `CUDA_TRY()`, `cudaGetErrorName()`, `sanitizerSubscribe()`, `sanitizerEnableDomain()` before returning a pass/fail status.

## Dependencies
- Includes `iostream`.
- Includes `cuda_runtime.h`.
- Includes `sanitizer.h`.
- Includes `stddef.h`.
- Relies on CUDA toolkit headers and/or runtime libraries exposed by the local CMake target.

## Integration points
- Referenced by listed peers such as `sources/cmake/Tests/Cuda/Sanitizer/CMakeLists.txt`.
- Shares its directory with `CMakeLists.txt`, which together define the fixture behavior.

## Risks
- Runtime success depends on a working CUDA installation and the expected optional toolkit component being present.

## Test/build signals
- Uses process exit codes as the primary pass/fail signal for the enclosing CTest case or build step.
- Emits diagnostics directly to stdout/stderr when a check fails.
