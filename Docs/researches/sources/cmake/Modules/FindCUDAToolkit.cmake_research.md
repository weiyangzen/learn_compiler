# Research: sources/cmake/Modules/FindCUDAToolkit.cmake

## Purpose
`FindCUDAToolkit.cmake` locates an installed NVIDIA CUDA toolkit without requiring the project to enable the `CUDA` language. It resolves toolkit roots, version metadata, headers, `nvcc`, the runtime library, and a broad set of imported targets for CUDA component libraries and tools.

## Important APIs/data structures
- Result variables: `CUDAToolkit_FOUND`, `CUDAToolkit_VERSION`, `CUDAToolkit_INCLUDE_DIRS`, `CUDAToolkit_LIBRARY_DIR`, `CUDAToolkit_LIBRARY_SEARCH_DIRS`, `CUDAToolkit_BIN_DIR`.
- Root/version helpers: `_CUDAToolkit_find_root_dir()`, `_CUDAToolkit_guess_root_dir()`, `_CUDAToolkit_find_version_file()`, `_CUDAToolkit_parse_version_file()`, `_CUDAToolkit_find_failure_message()`.
- Import helper: `_CUDAToolkit_find_and_add_import_lib()` encapsulates `find_library()`, stub handling, include propagation, and dependency wiring for `CUDA::*` targets.
- Imported targets: umbrella `CUDA::toolkit`, runtime targets like `CUDA::cudart`, `CUDA::cudart_static`, driver target `CUDA::cuda_driver`, plus many toolkit libraries such as `CUDA::cublas`, `CUDA::cusolver`, `CUDA::cupti`, `CUDA::nvrtc`, `CUDA::nvtx3`, `CUDA::OpenCL`, `CUDA::bin2c`, `CUDA::sanitizer`.
- Internal cache/state: `_cmake_CUDAToolkit_include_directories`, `_cmake_CUDAToolkit_implicit_link_directories`, `CUDAToolkit_TARGET_DIR`, `CUDAToolkit_MATH_INCLUDE_DIR`, `_CUDAToolkit_Pop_ROOT_PATH`.

## Control flow
The file first checks whether CUDA compiler detection already populated toolkit metadata through `CMAKE_CUDA_COMPILER_TOOLKIT_ROOT`. If so, it trusts compiler-discovered paths and avoids a fresh search. Otherwise it performs a staged root search: compiler-derived paths, `CUDAToolkit_ROOT`, `ENV{CUDAToolkit_ROOT}`, `CUDA_PATH`/`PATH`, then platform-default install locations. When `nvcc` is found, it executes `nvcc -v __cmake_determine_cuda` and parses include and implicit link information from the verbose output; otherwise it falls back to `version.txt` or `version.json`.

After the root is known, the module computes the target directory for cross-compiling or non-`nvcc` cases, resolves headers and `cudart`, validates the package with `find_package_handle_standard_args()`, then derives canonical library search directories. If found, it constructs a large graph of imported targets with version-gated branches for newer toolkit features such as `nvJitLink`, `nvfatbin`, `cuFile`, `cudla`, `nvrtc_static`, `nvtx3_interop`, and the removal/deprecation path for `nvToolsExt`.

## Dependencies
- Core CMake helpers: `FindPackageHandleStandardArgs`, `CMakeParseImplicitLinkInfo`.
- Optional platform/toolchain integrations: `find_package(Threads REQUIRED)` for static runtime dependencies, `CMAKE_DL_LIBS`, Windows system libraries, `CMAKE_FIND_ROOT_PATH` adjustments for cross targets.
- External executables/files: `nvcc`, `version.txt`, `version.json`, toolkit headers such as `cuda_runtime.h` and `cublas_v2.h`.

## Integration points
- Designed for `find_package(CUDAToolkit ...)` consumers that need imported CUDA component targets without enabling CUDA as a language.
- Reuses `CMAKE_CUDA_*` compiler-detection results when CUDA language is enabled, so it integrates directly with compiler configuration.
- Exposes imported targets that downstream build logic can link to selectively instead of manually spelling library filenames.
- Adjusts `CMAKE_FIND_ROOT_PATH` temporarily during cross-compilation to find target-side CUDA artifacts.

## Risks
- Search behavior is intentionally conservative when multiple default-install toolkits exist; discovery can fail unless the caller sets `CUDAToolkit_ROOT` or controls `PATH`.
- The parser depends on `nvcc` verbose output structure and on version file formats; vendor layout changes can break discovery.
- Imported-target coverage is version- and layout-sensitive, especially for NVHPC splayed installs, stub libraries, CUPTI extras, and newly added/removed CUDA libraries.
- The module mutates global search state (`CMAKE_FIND_ROOT_PATH`) temporarily; failure paths rely on cleanup executing correctly.

## Test/build signals
- Positive signals: successful `find_package_handle_standard_args(CUDAToolkit ...)`, `CUDA::toolkit` plus requested component targets existing, and `CUDA_CUDART` resolving.
- Diagnostic signals: status messages for missing `cudart` or missing `cuda_runtime.h`, fatal errors for invalid host compiler settings or failed required searches, and configure-log output showing parsed `nvcc` include/link data.
- Build-time confidence comes from downstream linking against generated `CUDA::*` targets, especially static variants with transitive dependencies like `Threads`, `rt`, `dl`, or `Ws2_32.lib`.
