# Research: sources/cmake/Modules/FindEnvModules.cmake

## Purpose
`FindEnvModules.cmake` finds an Environment Modules implementation (`lmod` or `modulecmd`) and exposes script-mode CMake functions for loading, swapping, listing, and querying modules by mutating the current process environment.

## Important APIs/data structures
- Result variable: `EnvModules_FOUND`.
- Cache variable: `EnvModules_COMMAND`.
- Public functions: `env_module()`, `env_module_swap()`, `env_module_list()`, `env_module_avail()`.
- Internal transport: temporary generated CMake scripts derived from module shell output.

## Control flow
The module defines all helper functions before discovery. `env_module()` validates that `EnvModules_COMMAND` exists, parses optional output/result parameters, creates a temporary file with `mktemp`, then prefers `${MODULESHOME}/init/cmake` for direct CMake-shell module output. If that file does not exist, it falls back to `modulecmd sh`, parses shell commands like `unset`, `export`, and variable assignments, rewrites them into CMake commands, includes the temp file to apply environment changes, and removes it. `env_module_swap()`, `env_module_list()`, and `env_module_avail()` are convenience wrappers over `env_module()` that normalize output into CMake lists. At the end the module finds `lmod` or `modulecmd` and validates the executable with `find_package_handle_standard_args()`.

## Dependencies
- `FindPackageHandleStandardArgs`
- External tools: `mktemp`, `lmod` or `modulecmd`
- Environment variable `MODULESHOME` for preferred direct-CMake integration

## Integration points
- Intended primarily for `ctest -S` and `cmake -P` script contexts where environment changes must affect subsequent commands in the same process.
- Useful for HPC build orchestration that needs to load compiler/MPI/library stacks before invoking configure/build steps.

## Risks
- The shell-output parser is heuristic and may not cover every form emitted by Environment Modules implementations.
- Environment changes only persist within the running CMake/CTest process; using this in normal project configuration does not affect later build-tool invocations.
- `env_module_swap()` passes `RETURN_VARIABLE` to `env_module()` even though `env_module()` expects `RESULT_VARIABLE`, which looks like a likely bug in the wrapper path.

## Test/build signals
- `EnvModules_FOUND` proves the low-level command exists.
- Functional verification comes from successful `env_module(list ...)` or `env_module_avail(...)` calls returning normalized CMake lists.
- Nonzero `RESULT_VARIABLE` from wrapper calls is the runtime failure signal.
