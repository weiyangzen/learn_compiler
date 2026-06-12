# Research: sources/cmake/Modules/FindCUDA.cmake

## Purpose
`FindCUDA.cmake` is CMake’s deprecated, pre-first-class-CUDA integration layer. It does two jobs: discover a CUDA toolkit/runtime installation and expose convenience macros that compile `.cu` sources via generated `nvcc` custom commands. It predates CMake’s native `CUDA` language support, so much of the file is build-orchestration logic rather than pure package discovery.

## Important APIs/data structures
- Policy gates:
  - `CMP0146` removes the module entirely.
  - `CMP0147` blocks Visual Studio use when the newer policy forbids this legacy workflow.
- Discovery helpers and state:
  - `CUDA_FIND_HELPER_FILE`
  - `cuda_unset_include_and_libraries`
  - `cuda_find_library_local_first[_with_path_ext]`
  - cache variables like `CUDA_TOOLKIT_ROOT_DIR`, `CUDA_TOOLKIT_TARGET_DIR`, `CUDA_NVCC_EXECUTABLE`, `CUDA_VERSION`, `CUDA_INCLUDE_DIRS`, `CUDA_LIBRARIES`
- Build/dependency helpers:
  - `CUDA_INCLUDE_NVCC_DEPENDENCIES`
  - `CUDA_GET_SOURCES_AND_OPTIONS`
  - `CUDA_PARSE_NVCC_OPTIONS`
  - `CUDA_COMPUTE_BUILD_PATH`
  - `CUDA_WRAP_SRCS`
  - `CUDA_LINK_SEPARABLE_COMPILATION_OBJECTS`
- Public user-facing macros/functions:
  - `CUDA_INCLUDE_DIRECTORIES`
  - `CUDA_ADD_LIBRARY`
  - `CUDA_ADD_EXECUTABLE`
  - `CUDA_COMPILE`, `CUDA_COMPILE_PTX`, `CUDA_COMPILE_FATBIN`, `CUDA_COMPILE_CUBIN`
  - `CUDA_ADD_CUFFT_TO_TARGET`, `CUDA_ADD_CUBLAS_TO_TARGET`
  - `CUDA_BUILD_CLEAN_TARGET`
- Helper scripts under `FindCUDA/`:
  - `run_nvcc.cmake`
  - `make2cmake.cmake`
  - `parse_cubin.cmake`
  - `select_compute_arch.cmake`

## Control flow
1. Enforce policy-based availability and short-circuit internal test harness usage.
2. Initialize many configurable options controlling bitness, cubin generation, host compilation mode, host flag propagation, separable compilation, verbosity, and output locations.
3. Invalidate cached toolkit/include/library state when root directories change.
4. Discover the toolkit:
   - locate `nvcc`,
   - infer `CUDA_TOOLKIT_ROOT_DIR`,
   - handle cross-compilation target directories,
   - parse `nvcc --version`,
   - find headers and runtime/toolkit libraries.
5. Assemble `CUDA_LIBRARIES`, including static-runtime extras like `Threads`, `dl`, `rt`, or macOS rpath fragments when needed.
6. Discover helper toolkit libraries (`cufft`, `cublas`, `cusparse`, `curand`, `npp*`, `cusolver`, etc.) and expose convenience aggregates such as `CUDA_CUFFT_LIBRARIES`.
7. Detect an old CUDA SDK root for legacy consumers.
8. Run `find_package_handle_standard_args(CUDA ...)` to set `CUDA_FOUND`.
9. Load helper scripts and define source-wrapping/build macros.
10. `CUDA_WRAP_SRCS` becomes the core build path:
    - parse sources vs. nvcc options,
    - derive include dirs and compile definitions from target or directory properties,
    - compute host flags and per-config nvcc flags,
    - generate per-source build scripts using `configure_file` plus `file(GENERATE)`,
    - include and validate dependency files,
    - add `add_custom_command()` rules that call `cmake -P run_nvcc.cmake`.
11. Higher-level macros (`CUDA_ADD_LIBRARY`, `CUDA_ADD_EXECUTABLE`, `CUDA_COMPILE*`) layer target creation or phony generation on top of `CUDA_WRAP_SRCS`.
12. If separable compilation is enabled, an additional `nvcc -dlink` step is emitted through `CUDA_LINK_SEPARABLE_COMPILATION_OBJECTS`.

## Dependencies
- `FindPackageHandleStandardArgs` and sometimes `Threads`.
- External tools/libraries:
  - `nvcc`
  - CUDA toolkit headers and libraries
  - optional SDK layouts
- Internal helper scripts in `sources/cmake/Modules/FindCUDA/`.
- Generator properties and target/directory properties from the surrounding CMake project.

## Integration points
- Consumed via `find_package(CUDA)` in legacy projects.
- Exposes variable outputs for direct manual linking and macro-based build orchestration for CUDA sources.
- Pulls target include directories and compile definitions through generator expressions when wrapping sources attached to real targets.
- Includes `select_compute_arch.cmake`, allowing callers to derive `CUDA_NVCC_FLAGS` entries from architecture selectors.
- Produces custom commands and generated scripts that participate directly in the project’s build graph.

## Risks
- The module is deprecated and tightly coupled to pre-native-CUDA workflows; modern generators, policies, and toolchains can expose edge cases.
- A large amount of behavior is implemented via generated intermediary scripts and cached state, which makes debugging stale or misquoted flags difficult.
- Visual Studio handling is especially fragile, with policy gating, quoting exceptions, and documented race conditions when CUDA sources are reused across targets.
- Many library/version branches are hardcoded. Newer CUDA toolkits can outgrow the manual compatibility tables, especially for helper libraries and architecture support.
- `CUDA_WRAP_SRCS` depends on file naming, relative-path normalization, and custom-command dependency regeneration; small mistakes can cause nondeterministic incremental builds.

## Test/build signals
- Configure-time success is driven by `find_package_handle_standard_args(CUDA ...)`.
- Build-time signals are strong: missing helpers or compile failures raise `FATAL_ERROR` through generated scripts, and dependency files are explicitly regenerated when stale or invalid.
- `CUDA_VERBOSE_BUILD` exposes command lines and the helper scripts print clear status messages.
- `CUDA_BUILD_CLEAN_TARGET` gives a built-in recovery path for dependency-cache corruption by deleting generated `.depend` files.
