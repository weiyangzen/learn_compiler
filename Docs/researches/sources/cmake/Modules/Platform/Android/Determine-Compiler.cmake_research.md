# Research: sources/cmake/Modules/Platform/Android/Determine-Compiler.cmake

## Purpose
Android toolchain discovery helper that resolves compiler executables, prefixes, and ABI-specific metadata from the NDK or standalone layout.

## Important APIs/Data Structures
Defined entry points: macro `__android_determine_compiler`, macro `__android_determine_compiler`, macro `__android_determine_compiler`, macro `__android_determine_compiler`. Included modules: `${CMAKE_ANDROID_NDK}/build/cmake/hooks/pre/Determine-Compiler.cmake OPTIONAL`, `Platform/Android/Determine-Compiler-NDK`, `Platform/Android/Determine-Compiler-Standalone`, `${CMAKE_ANDROID_NDK}/build/cmake/hooks/post/Determine-Compiler.cmake OPTIONAL`. Key variables/properties: `__ANDROID_DETERMINE_COMPILER`, `_ANDROID_HOST_EXT`, `CMAKE_CXX_COMPILER_NAMES`, `_ANDROID_TOOL_NDK_TOOLCHAIN_VERSION`, `_ANDROID_TOOL_C_COMPILER`, `_ANDROID_TOOL_C_TOOLCHAIN_MACHINE`, `_ANDROID_TOOL_C_TOOLCHAIN_VERSION`, `_ANDROID_TOOL_C_COMPILER_EXTERNAL_TOOLCHAIN`, `_ANDROID_TOOL_C_TOOLCHAIN_PREFIX`, `_ANDROID_TOOL_C_TOOLCHAIN_SUFFIX`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. Validation failures stop configuration early with explicit diagnostics when prerequisites or inferred layouts are invalid. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
Direct module dependencies: `${CMAKE_ANDROID_NDK}/build/cmake/hooks/pre/Determine-Compiler.cmake OPTIONAL`, `Platform/Android/Determine-Compiler-NDK`, `Platform/Android/Determine-Compiler-Standalone`, `${CMAKE_ANDROID_NDK}/build/cmake/hooks/post/Determine-Compiler.cmake OPTIONAL`. External/runtime dependencies: `Android NDK layout/files`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
