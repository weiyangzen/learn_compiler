# Research: sources/cmake/Modules/Platform/Android/Determine-Compiler-NDK.cmake

## Purpose
Android toolchain discovery helper that resolves compiler executables, prefixes, and ABI-specific metadata from the NDK or standalone layout.

## Important APIs/Data Structures
Notable invoked helpers: `continue`. Key variables/properties: `_ANDROID_TOOL_NDK_TOOLCHAIN_VERSION`, `_ANDROID_TOOL_C_COMPILER`, `_ANDROID_TOOL_C_TOOLCHAIN_MACHINE`, `_ANDROID_TOOL_C_TOOLCHAIN_VERSION`, `_ANDROID_TOOL_C_COMPILER_EXTERNAL_TOOLCHAIN`, `_ANDROID_TOOL_C_TOOLCHAIN_PREFIX`, `_ANDROID_TOOL_C_TOOLCHAIN_SUFFIX`, `_ANDROID_TOOL_CXX_COMPILER`, `_ANDROID_TOOL_CXX_TOOLCHAIN_MACHINE`, `_ANDROID_TOOL_CXX_TOOLCHAIN_VERSION`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. Validation failures stop configuration early with explicit diagnostics when prerequisites or inferred layouts are invalid. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
External/runtime dependencies: `Android NDK layout/files`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
