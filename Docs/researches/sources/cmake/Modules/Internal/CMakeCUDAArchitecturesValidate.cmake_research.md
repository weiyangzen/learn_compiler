# Research: sources/cmake/Modules/Internal/CMakeCUDAArchitecturesValidate.cmake

## Purpose
This validation helper checks that `CMAKE_<lang>_ARCHITECTURES` is either unset or a non-empty, syntactically valid CUDA architecture specification.

## Important APIs/Data Structures
- Entry point: `cmake_cuda_architectures_validate(lang)`.
- Valid forms: semicolon-separated integers with optional `a`/`f` suffixes and optional `-real`/`-virtual`, or the special values `all`, `all-major`, `native`.
- Failure path uses `message(FATAL_ERROR ...)`.

## Control Flow
If the architecture variable is defined, the function rejects an empty string, rejects literal quote characters, and finally checks the whole value against a regular expression covering supported per-architecture tokens and special keywords.

## Dependencies
- Operates only on the caller-visible cache/normal variable `CMAKE_<lang>_ARCHITECTURES`.

## Integration Points
- Intended to run before CMake expands special CUDA architecture values or generates compiler flags.

## Risks
- The regex is the contract; any future architecture syntax change must be reflected here or valid values will be rejected.
- Because the function is fatal on invalid input, mistakes in toolchain files or cache presets stop configuration immediately.

## Test/Build Signals
- Successful validation is silent.
- Invalid values fail configuration with explicit messages explaining the accepted forms.
