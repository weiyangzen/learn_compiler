# Research: sources/cmake/Modules/Platform/Android/Determine-Compiler-Standalone.cmake

## Purpose
Android toolchain discovery helper that resolves compiler executables, prefixes, and ABI-specific metadata from the NDK or standalone layout.

## Important APIs/Data Structures
Notable invoked helpers: `break`. Key variables/properties: `_ANDROID_TOOL_C_COMPILER`, `_ANDROID_TOOL_CXX_COMPILER`, `_ANDROID_TOOL_PREFIX`, `_CMAKE_TOOLCHAIN_PREFIX`, `_ANDROID_TOOL_C_TOOLCHAIN_VERSION`, `_ANDROID_TOOL_C_TOOLCHAIN_PREFIX`, `_ANDROID_TOOL_C_TOOLCHAIN_SUFFIX`, `_ANDROID_TOOL_CXX_TOOLCHAIN_MACHINE`, `_ANDROID_TOOL_CXX_TOOLCHAIN_VERSION`, `_ANDROID_TOOL_CXX_TOOLCHAIN_PREFIX`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. It shells out to host tools to inspect toolchain capabilities, SDK paths, NDK metadata, or external test runners. Validation failures stop configuration early with explicit diagnostics when prerequisites or inferred layouts are invalid.

## Dependencies
External/runtime dependencies: `dump`, `clang`, `clang++`, `gcc`, `g++`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Behavior depends on host tool availability and output formats, so vendor or version changes can silently break detection logic. Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
Relies on external command exit codes and parsed stdout/stderr during configuration.
