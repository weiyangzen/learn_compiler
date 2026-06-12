# Research: sources/cmake/Modules/Platform/GNU.cmake

## Purpose
Platform definition module that sets system-specific library naming, search paths, compiler/linker defaults, and generator integration knobs.

## Important APIs/Data Structures
Included modules: `Platform/UnixPaths`. Key variables/properties: `CMAKE_DL_LIBS`, `CMAKE_SHARED_LIBRARY_C_FLAGS`, `CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_RPATH_ORIGIN_TOKEN`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_C_FLAG`, `CMAKE_SHARED_LIBRARY_SONAME_C_FLAG`, `CMAKE_EXE_EXPORTS_C_FLAG`, `CMAKE_PLATFORM_USES_PATH_WHEN_NO_SONAME`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules.

## Dependencies
Direct module dependencies: `Platform/UnixPaths`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Results are cached internally, which can preserve stale detection state across re-configures unless users clear the build tree or cache entries.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
