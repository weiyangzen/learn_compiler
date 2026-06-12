# Research: sources/cmake/Modules/Platform/HP-UX.cmake

## Purpose
Platform definition module that sets system-specific library naming, search paths, compiler/linker defaults, and generator integration knobs.

## Important APIs/Data Structures
Included modules: `Platform/UnixPaths`. Key variables/properties: `CMAKE_PLATFORM_REQUIRED_RUNTIME_PATH`, `CMAKE_SHARED_LIBRARY_SUFFIX`, `CMAKE_FIND_LIBRARY_SUFFIXES`, `CMAKE_EXTRA_SHARED_LIBRARY_SUFFIXES`, `CMAKE_DL_LIBS`, `CMAKE_SHARED_LIBRARY_LINK_C_WITH_RUNTIME_PATH`, `CMAKE_LINK_DEPENDENT_LIBRARY_DIRS`, `CMAKE_PLATFORM_USES_PATH_WHEN_NO_SONAME`, `CMAKE_SYSTEM_LIBRARY_PATH`, `CMAKE_PLATFORM_IMPLICIT_LINK_DIRECTORIES`.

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
