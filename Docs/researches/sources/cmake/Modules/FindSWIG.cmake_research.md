# Research: sources/cmake/Modules/FindSWIG.cmake

## Purpose
`FindSWIG.cmake` locates the SWIG executable, validates its version against requested constraints, discovers the SWIG library directory, and optionally checks which language backends are supported.

## Important APIs/data structures
- Helper functions `_swig_get_version` and `_swig_validate_find_executable` encapsulate executable probing and version validation.
- `_SWIG_NAMES` is a dynamically assembled executable-name candidate list based on requested version or range.
- `SWIG_EXECUTABLE`, `SWIG_DIR`, `SWIG_VERSION`, and per-language booleans like `SWIG_python_FOUND` are the core outputs.
- `_SWIG_REASON_FAILURE` is a cache-backed diagnostic string used to improve failure messages.

## Control flow
The module builds a list of candidate executable names such as `swig4.0`, `swig3.0`, or `swig2.0`, then calls `find_program` with `_swig_validate_find_executable` as a validator so unusable or wrong-version binaries are rejected during search. Once an executable is found, it runs `swig -swiglib` to determine the library directory and `swig -version` to capture the version string. If components were requested, it also runs `swig -help` and parses wrapper-generation lines to mark supported language backends. `find_package_handle_standard_args` then evaluates required variables, version ranges, and component availability in one place.

## Dependencies
- Uses `execute_process`, `find_program` with a validator callback, `find_path`, and `FindPackageHandleStandardArgs`.
- Integrates naturally with `UseSWIG.cmake` by setting `SWIG_USE_FILE` when found.

## Integration points
- Main entry point is `find_package(SWIG [version] [COMPONENTS ...])`.
- Component names correspond to `swig_add_library(LANGUAGE ...)` values, so the module feeds directly into downstream binding generation logic.
- `SWIG_USE_FILE` bridges discovery into the older `UseSWIG` workflow.

## Risks
- Component detection is based on parsing `swig -help` output, which assumes stable phrasing in SWIG help text.
- The custom validator makes search more correct, but it also means odd wrapper scripts or broken installs are rejected early and may be harder for users to override mentally.
- The module is executable-centric; it does not validate that the reported `SWIG_DIR` contains a fully usable standard library beyond the presence of `swig.swg`.

## Test/build signals
- `swig -version` and `swig -swiglib` are the decisive executable-health signals.
- Component discovery via `swig -help` is an additional capability signal beyond mere presence.
- `find_package_handle_standard_args(... HANDLE_COMPONENTS HANDLE_VERSION_RANGE ...)` centralizes both version and component validation.
