# Research: sources/cmake/Modules/Internal/CMakeCUDAFindToolkit.cmake

## Purpose
This macro locates the CUDA toolkit associated with the configured CUDA compiler, derives toolkit/library roots, and extracts the toolkit version needed by later CUDA configuration steps.

## Important APIs/Data Structures
- Entry point: `cmake_cuda_find_toolkit(lang lang_var_)`.
- Key outputs: `${lang_var_}TOOLKIT_ROOT`, `${lang_var_}LIBRARY_ROOT`, `${lang_var_}TOOLKIT_LIBRARY_ROOT`, `${lang_var_}TOOLKIT_VERSION`.
- Search inputs: `CUDAToolkit_ROOT`, environment `CUDAToolkit_ROOT`, `CUDA_PATH`, platform default install paths, `CMAKE_SYSROOT`, `CMAKE_SYSROOT_LINK`.
- Uses `nvcc -v __cmake_determine_cuda` and sometimes `nvcc --version`.

## Control Flow
If the compiler ID is `NVIDIA`, the compiler path itself is treated as the `nvcc` executable. Otherwise the macro searches explicit roots first, then generic system paths, and finally known platform installation layouts, failing hard if it cannot find `nvcc`. It interrogates `nvcc -v` to infer the toolkit root and sometimes the NVVM library root, then resolves library roots with sysroot-aware fallbacks. For Clang-based CUDA it separately runs `nvcc --version` to recover the toolkit version string and exports all discovered paths back through the caller’s variable prefix.

## Dependencies
- Requires compiler ID discovery and a valid CUDA compiler path.
- Uses `find_program`, `execute_process`, and filesystem layout assumptions for standard toolkit and distro packages.

## Integration Points
- Upstream of CUDA architecture selection, implicit include/library parsing, and device-link configuration.
- Similar to `FindCUDAToolkit` but internal and stricter because it can issue fatal errors.

## Risks
- Toolkit layout inference is heuristic because different distributions ship `nvcc` differently.
- If the compiler output format changes, the regexes for `TOP=` and `NVVMIR_LIBRARY_DIR=` can fail.
- Sysroot handling has several fallbacks; unusual cross environments may still miss the correct root.

## Test/Build Signals
- Success populates toolkit root/version variables and avoids fatal errors.
- Failure surfaces as explicit `FATAL_ERROR` messages like `Failed to find nvcc` or `Couldn't find CUDA library root.`
