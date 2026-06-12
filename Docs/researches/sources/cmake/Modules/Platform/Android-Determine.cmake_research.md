# Research: sources/cmake/Modules/Platform/Android-Determine.cmake

## Purpose
Top-level Android platform detector that discovers the NDK/toolchain, ABI, host tag, API level, and sysroot layout before compiler configuration.

## Important APIs/Data Structures
Included modules: `${CMAKE_ANDROID_NDK}/build/cmake/hooks/pre/Android-Determine.cmake OPTIONAL`, `"${CMAKE_ANDROID_NDK}/build/cmake/platforms.cmake" OPTIONAL RESULT_VARIABLE _INCLUDED_PLATFORMS`, `"${CMAKE_ANDROID_NDK}/build/cmake/abis.cmake" OPTIONAL RESULT_VARIABLE _INCLUDED_ABIS`, `${CMAKE_ANDROID_NDK}/build/cmake/hooks/post/Android-Determine.cmake OPTIONAL`. Notable invoked helpers: `break`, `separate_arguments`. Key variables/properties: `CMAKE_SYSTEM_PROCESSOR`, `CMAKE_ANDROID_NDK_TOOLCHAIN_VERSION`, `_ANDROID_SYSROOT_NDK`, `_ANDROID_SYSROOT_API`, `_ANDROID_SYSROOT_ARCH`, `_ANDROID_SYSROOT_STANDALONE_TOOLCHAIN`, `CMAKE_ANDROID_NDK`, `CMAKE_ANDROID_STANDALONE_TOOLCHAIN`, `_ANDROID_STANDALONE_TOOLCHAIN_API`, `_ANDROID_API_LEVEL_CLANG_REGEX`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. It shells out to host tools to inspect toolchain capabilities, SDK paths, NDK metadata, or external test runners. Validation failures stop configuration early with explicit diagnostics when prerequisites or inferred layouts are invalid. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
Direct module dependencies: `${CMAKE_ANDROID_NDK}/build/cmake/hooks/pre/Android-Determine.cmake OPTIONAL`, `"${CMAKE_ANDROID_NDK}/build/cmake/platforms.cmake" OPTIONAL RESULT_VARIABLE _INCLUDED_PLATFORMS`, `"${CMAKE_ANDROID_NDK}/build/cmake/abis.cmake" OPTIONAL RESULT_VARIABLE _INCLUDED_ABIS`, `${CMAKE_ANDROID_NDK}/build/cmake/hooks/post/Android-Determine.cmake OPTIONAL`. External/runtime dependencies: `msbuild`, `clang`, `Android NDK layout/files`, `target sysroot contents`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Behavior depends on host tool availability and output formats, so vendor or version changes can silently break detection logic. Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
Relies on external command exit codes and parsed stdout/stderr during configuration. Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
