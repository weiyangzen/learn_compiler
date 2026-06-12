# Research: sources/cmake/Modules/CMakeTestCUDACompiler.cmake

## Purpose
- Validates the CUDA compiler, captures ABI and feature information, derives native architectures for NVIDIA toolchains, and filters implicit link metadata for later use.

## Important APIs/Data Structures
- Key state includes `CMAKE_CUDA_COMPILER_WORKS`, `CMAKE_CUDA_COMPILER_ID`, `CMAKE_CUDA_ABI_COMPILED`, `CMAKE_CUDA_ARCHITECTURES_NATIVE`, `CMAKE_CUDA_IMPLICIT_LINK_LIBRARIES`, and the generated `CMakeCUDACompiler.cmake`.
- The module uses `__CMAKE_CUDA_COMPILER_OUTPUT` for diagnostics and may mirror host implicit link data when `CMAKE_CUDA_SIMULATE_ID` is `MSVC`.

## Control Flow
- Forced mode returns success immediately; otherwise the module clears stale cache state and first rejects unidentified CUDA compilers with a clear fatal diagnostic.
- It then runs ABI detection, uses ABI success to skip the minimal-source test, and for NVIDIA compilers executes `cmake_cuda_architectures_native` to discover native GPU architectures.
- After a successful direct test or ABI probe, it determines compiler support features, normalizes implicit link libraries, optionally filters NVCC-specific implicit info, configures `CMakeCUDACompiler.cmake`, and includes it.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, `CMakeDetermineCompilerSupport.cmake`, `Internal/CMakeCUDAArchitecturesNative`, `Internal/CMakeCUDAFilterImplicitLibs`, `Internal/CMakeNVCCFilterImplicitInfo`, and `CMakeCUDACompiler.cmake.in`.

## Integration Points
- Central to `enable_language(CUDA)` and to later CUDA target generation, especially architecture defaults and implicit linker metadata.

## Risks
- Compiler-ID failure is fatal before any compile attempt, so unsupported wrappers or future compiler brands need detection support elsewhere first.
- Implicit-link adjustments are toolchain-specific; incorrect filtering can break downstream link lines.

## Test/Build Signals
- Successful configuration yields `CMAKE_CUDA_COMPILER_WORKS`, generated `CMakeCUDACompiler.cmake`, and often populated architecture metadata.
- Failures surface as explicit `CHECK_FAIL` diagnostics or an early unsupported-compiler fatal error.
