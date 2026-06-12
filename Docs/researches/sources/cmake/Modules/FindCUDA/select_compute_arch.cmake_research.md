# Research: sources/cmake/Modules/FindCUDA/select_compute_arch.cmake

## Purpose
`select_compute_arch.cmake` encapsulates architecture-selection logic for legacy `FindCUDA` consumers. It maps user-facing architecture selectors such as `Auto`, `Common`, `All`, named GPU generations, and explicit compute capability numbers into the concrete `-gencode` flags passed to `nvcc`.

## Important APIs/data structures
- Global architecture tables:
  - `CUDA_KNOWN_GPU_ARCHITECTURES`
  - `CUDA_COMMON_GPU_ARCHITECTURES`
  - `CUDA_ALL_GPU_ARCHITECTURES`
  - `CUDA_LIMIT_GPU_ARCHITECTURE`
- `CUDA_DETECT_INSTALLED_GPUS(OUT_VARIABLE)` generates and `try_run`s a small CUDA/C++ probe program that prints installed device compute capabilities.
- `CUDA_SELECT_NVCC_ARCH_FLAGS(out_variable [architectures...])` is the public API. It returns:
  - `${out_variable}` as a list of `-gencode` flags
  - `${out_variable}_readable` as a readable `sm_*` / `compute_*` string list
- The file also supports direct script-mode introspection with `CMAKE_SCRIPT_MODE_FILE`, printing the current architecture tables.

## Control flow
1. If CUDA is loaded as a first-class language, infer `CUDA_VERSION` from `CMAKE_CUDA_COMPILER_VERSION`.
2. Seed baseline architecture tables, then mutate them based on toolkit version thresholds (`8.0`, `9.0`, `10.0`, `11.0`, `11.1`) to add/remove supported GPU generations and capabilities.
3. In script mode, print the resulting tables for inspection.
4. `CUDA_DETECT_INSTALLED_GPUS`:
   - writes a small runtime probe source file,
   - `try_run`s it,
   - extracts capability numbers from program output,
   - caches `CUDA_GPU_DETECT_OUTPUT`,
   - falls back to common architectures when detection fails,
   - clamps detected architectures that exceed the toolkit’s supported limit.
5. `CUDA_SELECT_NVCC_ARCH_FLAGS`:
   - defaults empty input to `Auto`,
   - expands `All`, `Common`, or `Auto`,
   - parses each item as either a named architecture, explicit `X.Y`, `X.Y(Z.W)`, or `X.Y+PTX`,
   - accumulates binary (`sm_`) and PTX (`compute_`) targets,
   - removes duplicates and emits final `-gencode` pairs.

## Dependencies
- Used by `FindCUDA.cmake` via `include(...)`.
- Depends on CMake features such as `try_run`, `file(WRITE)`, regex/list operations, and optionally a working CUDA toolchain/runtime for autodetection.
- Links autodetection probes against `CUDA_INCLUDE_DIRS` and `CUDA_LIBRARIES` when CUDA is not enabled as a language.

## Integration points
- Public entry point for callers that want to append architecture flags into `CUDA_NVCC_FLAGS`.
- Shares `CUDA_VERSION`, `CUDA_INCLUDE_DIRS`, and `CUDA_LIBRARIES` state with the parent `FindCUDA` module.
- Cached `CUDA_GPU_DETECT_OUTPUT` stabilizes repeated configure runs after a successful hardware probe.

## Risks
- Architecture tables are manually curated and lag toolkit evolution; the file warns implicitly by hardcoding only support through Ampere-era capabilities.
- Autodetection uses `try_run`, which is problematic in constrained cross-compilation or non-runnable configure environments.
- The fallback from unsupported detected architectures to the last common architecture may hide that a newer GPU is being compiled for a lower target.
- Unknown architecture names trigger `SEND_ERROR`, which can leave partially computed state during configure.

## Test/build signals
- Script mode (`cmake -P`) prints architecture tables, which is a lightweight self-check.
- `message(STATUS "Autodetected CUDA architecture(s): ...")` reports successful GPU probing.
- `message(SEND_ERROR ...)` identifies unsupported architecture tokens.
- The practical build signal is whether the emitted `-gencode` list matches the toolkit and target hardware expectations.
