# Research: sources/cmake/Modules/Internal/CMakeCUDAArchitecturesNative.cmake

## Purpose
This function runs the compiler-ABI probe binary to detect the native CUDA GPU architecture(s) present on the build machine and exports them in CMake’s architecture-list format.

## Important APIs/Data Structures
- Entry point: `cmake_cuda_architectures_native(lang)`.
- Executes `${CMAKE_PLATFORM_INFO_DIR}/CMakeDetermineCompilerABI_<lang>.bin`.
- Output variable: `CMAKE_<lang>_ARCHITECTURES_NATIVE`.
- Special CI hook: environment variable `CMAKE_CUDA_ARCHITECTURES_NATIVE_CLAMP`.

## Control Flow
The function runs the previously generated ABI probe binary and captures stdout/stderr. On success it either takes the raw architecture list or clamps each architecture into the supported range defined by `CMAKE_<lang>_ARCHITECTURES_ALL` when the CI-only environment hook is set. It removes duplicates, appends `-real` to each detected architecture, and exports the result. On failure it logs a configure-time diagnostic instead of throwing a fatal error.

## Dependencies
- Depends on a successfully built ABI probe binary in `CMAKE_PLATFORM_INFO_DIR`.
- Optionally depends on `CMAKE_<lang>_ARCHITECTURES_ALL` when clamping is enabled.

## Integration Points
- Used to implement the special `native` architecture value.
- Works with the validation and “all” helpers in the CUDA architecture pipeline.

## Risks
- Native detection is runtime-dependent and can fail on remote, virtualized, or headless environments even when the compiler itself works.
- The clamp behavior is undocumented and aimed at CMake CI, so external consumers should not rely on it as a stable public contract.

## Test/Build Signals
- Success yields a non-empty `CMAKE_<lang>_ARCHITECTURES_NATIVE` list with `-real` suffixes.
- Failure produces a `message(CONFIGURE_LOG ...)` entry describing the probe output.
