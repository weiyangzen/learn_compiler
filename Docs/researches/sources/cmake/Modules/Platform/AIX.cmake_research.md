# Research: sources/cmake/Modules/Platform/AIX.cmake

## Purpose
Base AIX platform definition that establishes library naming, runtime path requirements, and archive semantics for the system.

## Important APIs/Data Structures
Included modules: `Platform/UnixPaths`. Key variables/properties: `CMAKE_SHARED_LIBRARY_PREFIX`, `CMAKE_SHARED_LIBRARY_SUFFIX`, `CMAKE_SHARED_LIBRARY_ARCHIVE_SUFFIX`, `CMAKE_AIX_IMPORT_FILE_PREFIX`, `CMAKE_AIX_IMPORT_FILE_SUFFIX`, `CMAKE_DL_LIBS`, `CMAKE_PLATFORM_REQUIRED_RUNTIME_PATH`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules.

## Dependencies
Direct module dependencies: `Platform/UnixPaths`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
The module encodes niche platform conventions that are difficult to exercise in mainstream CI, so regressions may persist until users on that platform report them.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
