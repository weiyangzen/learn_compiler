# Research: sources/cmake/Modules/Platform/Apple-GNU.cmake

## Purpose
Module whose local job is centered on `include_guard()` within the CMake platform/configuration pipeline.

## Important APIs/Data Structures
Defined entry points: macro `__apple_compiler_gnu`, macro `cmake_gnu_set_sysroot_flag`, macro `cmake_gnu_set_osx_deployment_target_flag`. Key variables/properties: `CMAKE_${lang}_VERBOSE_FLAG`, `CMAKE_SHARED_LIBRARY_CREATE_${lang}_FLAGS`, `CMAKE_SHARED_MODULE_CREATE_${lang}_FLAGS`, `CMAKE_${lang}_SYSTEM_FRAMEWORK_SEARCH_FLAG`, `CMAKE_${lang}_LINK_LIBRARY_USING_FRAMEWORK`, `CMAKE_${lang}_LINK_LIBRARY_USING_FRAMEWORK_SUPPORTED`, `CMAKE_LINK_LIBRARY_FRAMEWORK_ATTRIBUTES`, `CMAKE_${lang}_USING_LINKER_SYSTEM`, `CMAKE_${lang}_USING_LINKER_APPLE_CLASSIC`, `CMAKE_${lang}_SYSROOT_FLAG`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It shells out to host tools to inspect toolchain capabilities, SDK paths, NDK metadata, or external test runners.

## Dependencies
External/runtime dependencies: `gcc`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Behavior depends on host tool availability and output formats, so vendor or version changes can silently break detection logic. Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Apple SDK, linker, and toolchain behavior changes can invalidate hard-coded flags, deployment-target rules, or workaround conditions.

## Test/Build Signals
Emits explicit CMake check messages, which show up in configure logs as direct success/failure indicators. Relies on external command exit codes and parsed stdout/stderr during configuration. Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
