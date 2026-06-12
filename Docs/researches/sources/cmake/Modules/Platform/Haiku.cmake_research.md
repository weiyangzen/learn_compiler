# Research: sources/cmake/Modules/Platform/Haiku.cmake

## Purpose
Platform definition module that sets system-specific library naming, search paths, compiler/linker defaults, and generator integration knobs.

## Important APIs/Data Structures
Key variables/properties: `CMAKE_DL_LIBS`, `CMAKE_SHARED_LIBRARY_C_FLAGS`, `CMAKE_SHARED_LIBRARY_CREATE_C_FLAGS`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG_SEP`, `CMAKE_SHARED_LIBRARY_RPATH_ORIGIN_TOKEN`, `CMAKE_SHARED_LIBRARY_RPATH_LINK_C_FLAG`, `CMAKE_SHARED_LIBRARY_SONAME_C_FLAG`, `CMAKE_EXE_EXPORTS_C_FLAG`, `CMAKE_LINK_GROUP_USING_RESCAN`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It shells out to host tools to inspect toolchain capabilities, SDK paths, NDK metadata, or external test runners.

## Dependencies
External/runtime dependencies: `gcc`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Behavior depends on host tool availability and output formats, so vendor or version changes can silently break detection logic.

## Test/Build Signals
Relies on external command exit codes and parsed stdout/stderr during configuration. Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
