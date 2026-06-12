# Research: sources/cmake/Modules/CMakeTestHIPCompiler.cmake

## Purpose
- Validates the HIP compiler, records ABI and feature information, derives native architectures for NVIDIA-backed HIP, and filters implicit CUDA-like linker metadata.

## Important APIs/Data Structures
- Key variables include `CMAKE_HIP_COMPILER_WORKS`, `CMAKE_HIP_ABI_COMPILED`, `CMAKE_HIP_ARCHITECTURES_NATIVE`, `CMAKE_HIP_IMPLICIT_LINK_LIBRARIES`, `CMAKE_HIP_CUDA_*`, and generated `CMakeHIPCompiler.cmake`.
- Temporarily stores and restores `CMAKE_HIP_FLAGS` and `CMAKE_TRY_COMPILE_TARGET_TYPE`.

## Control Flow
- Forced mode exits early; otherwise the module may append `--cuda-host-only` for Clang HIP toolchains that are not targeting `spirv`.
- It runs ABI detection first and treats success as sufficient proof of a working compiler, additionally querying native GPU architectures when the compiler ID is `NVIDIA`.
- If a direct smoke test is still needed, it compiles a minimal HIP source that rejects plain C/C++ compilers, then performs feature detection, NVCC-style implicit-info filtering for NVIDIA, implicit-library filtering, writes `CMakeHIPCompiler.cmake`, and restores saved flags and target-type state.

## Dependencies
- Depends on `CMakeTestCompilerCommon`, `CMakeDetermineCompilerABI.cmake`, `CMakeDetermineCompilerSupport.cmake`, `Internal/CMakeCUDAArchitecturesNative`, `Internal/CMakeNVCCFilterImplicitInfo`, `Internal/CMakeCUDAFilterImplicitLibs`, and `CMakeHIPCompiler.cmake.in`.

## Integration Points
- Part of `enable_language(HIP)` and later HIP target generation, especially for architecture defaults and implicit-link cleanup.

## Risks
- The CUDA-like filtering path is heavily vendor-specific.
- Temporary mutation of `CMAKE_HIP_FLAGS` means future edits need to preserve restoration paths carefully.

## Test/Build Signals
- Positive outcomes include `CMAKE_HIP_COMPILER_WORKS`, generated compiler metadata, and possibly native architecture discovery.
- Failures are reported as `CHECK_FAIL` plus a fatal error with the `try_compile` output.
