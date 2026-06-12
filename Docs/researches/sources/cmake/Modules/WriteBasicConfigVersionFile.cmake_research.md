# Research: sources/cmake/Modules/WriteBasicConfigVersionFile.cmake

## Purpose
Deprecated compatibility wrapper for generating package version files, functionally mirroring `write_basic_package_version_file()` from `CMakePackageConfigHelpers`.

## Important APIs/Data Structures
- `function(WRITE_BASIC_CONFIG_VERSION_FILE _filename)`.
- Argument parsing through `cmake_parse_arguments(CVF ...)`.
- Template resolution to `${CMAKE_ROOT}/Modules/BasicConfigVersion-<compat>.cmake.in`.
- Optional injected architecture check snippet `CVF_ARCH_INDEPENDENT_CHECK`.

## Control Flow
- Parses `VERSION`, `COMPATIBILITY`, and `ARCH_INDEPENDENT`.
- Rejects unknown arguments.
- Maps `ExactVersion` onto the `SamePatchVersion` template.
- Validates the chosen compatibility template exists.
- Uses `CVF_VERSION` if given, otherwise falls back to `PROJECT_VERSION`, else errors.
- If the package is not architecture-independent, injects a `CMAKE_SIZEOF_VOID_P` compatibility check into the generated file.
- Calls `configure_file(... @ONLY)` to write the version file.

## Dependencies
- Depends on the corresponding `BasicConfigVersion-*.cmake.in` templates in `${CMAKE_ROOT}/Modules`.
- Uses `PROJECT_VERSION` and `CMAKE_SIZEOF_VOID_P` when available.

## Integration Points
- Older projects can continue calling `WRITE_BASIC_CONFIG_VERSION_FILE` while migrating toward `CMakePackageConfigHelpers`.
- The generated file is consumed by downstream `find_package(... CONFIG)` version checks.

## Risks
- Compatibility semantics depend on stringly-typed `COMPATIBILITY` values.
- Architecture suitability is embedded as generated script text, which can be overlooked when debugging.
- Deprecated API means fewer future guarantees.

## Test/Build Signals
- Mis-specified compatibility or missing version becomes a configure-time `FATAL_ERROR`.
- Successful execution writes the target version file only; there is no build-stage behavior.
