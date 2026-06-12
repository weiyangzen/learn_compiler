# Research: sources/cmake/Modules/Platform/Darwin.cmake

## Purpose
Core Darwin platform definition that sets shared-library semantics, framework search policy, install-name behavior, and implicit Apple search paths.

## Important APIs/Data Structures
Included modules: `Platform/UnixPaths`. Notable invoked helpers: `break`. Key variables/properties: `CMAKE_MACOSX_BUNDLE`, `CMAKE_FIND_ROOT_PATH`, `CMAKE_FIND_ROOT_PATH_MODE_LIBRARY`, `CMAKE_FIND_ROOT_PATH_MODE_INCLUDE`, `CMAKE_FIND_ROOT_PATH_MODE_PACKAGE`, `CMAKE_SHARED_LIBRARY_PREFIX`, `CMAKE_SHARED_LIBRARY_SUFFIX`, `CMAKE_EXTRA_SHARED_LIBRARY_SUFFIXES`, `CMAKE_SHARED_MODULE_PREFIX`, `CMAKE_SHARED_MODULE_SUFFIX`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. It shells out to host tools to inspect toolchain capabilities, SDK paths, NDK metadata, or external test runners.

## Dependencies
Direct module dependencies: `Platform/UnixPaths`. External/runtime dependencies: `brew`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Behavior depends on host tool availability and output formats, so vendor or version changes can silently break detection logic. Apple SDK, linker, and toolchain behavior changes can invalidate hard-coded flags, deployment-target rules, or workaround conditions.

## Test/Build Signals
Relies on external command exit codes and parsed stdout/stderr during configuration. Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
