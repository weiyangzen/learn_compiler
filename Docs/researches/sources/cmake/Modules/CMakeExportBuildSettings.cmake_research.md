# Research: sources/cmake/Modules/CMakeExportBuildSettings.cmake

## Purpose
This deprecated module exists only as a compatibility stub for projects that still call `CMAKE_EXPORT_BUILD_SETTINGS`. Instead of exporting usable build settings, it now blocks modern use and emits a template file that explains why the mechanism was removed.

## Important APIs/data structures
Its only API is the macro `CMAKE_EXPORT_BUILD_SETTINGS(SETTINGS_FILE)`. The notable variables are `CMAKE_MINIMUM_REQUIRED_VERSION` for the hard failure gate and the `SETTINGS_FILE` argument used with `configure_file`.

## Control flow
At load time it checks whether the project requires CMake 2.7 or newer; if so, inclusion fails immediately with a fatal error explaining that the feature was dropped in 2.8. If the legacy include somehow remains viable, the macro either configures `CMakeBuildSettings.cmake.in` into the requested output path or emits `SEND_ERROR` when no filename was provided.

## Dependencies
The file depends on `configure_file` and the template `CMakeBuildSettings.cmake.in`. It also assumes inclusion order where `CMAKE_MINIMUM_REQUIRED_VERSION` is already defined.

## Integration points
Historically it paired with `CMakeImportBuildSettings.cmake`, but in current CMake the integration point is effectively a refusal path that tells downstream projects to remove both modules. Any generated output is intentionally nonfunctional and serves only as a diagnostic artifact.

## Risks
The main risk is legacy project code continuing to rely on an interface that no longer exports meaningful compiler state, causing confusing downstream behavior if callers ignore the diagnostics. Because the module can fail at include time in modern projects, it can block configuration early in old codebases that have not been updated.

## Test/build signals
The primary signal is a fatal error during inclusion for projects with `cmake_minimum_required` 2.7 or newer. In older compatibility scenarios, a missing argument triggers `SEND_ERROR`, and a provided path results in a configured stub file rather than real exported settings.
