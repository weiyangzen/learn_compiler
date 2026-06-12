# Research: sources/cmake/Modules/Platform/Android-Common.cmake

## Purpose
Shared Android compiler setup that validates STL mode, accumulates ABI flags, and applies sysroot, exception, RTTI, and library defaults.

## Important APIs/Data Structures
Defined entry points: macro `__android_stl`, macro `__android_stl`, macro `__android_stl`, macro `__android_stl`, macro `__android_stl_inc`, macro `__android_stl_lib`, macro `__android_stl`, macro `__android_stl`. Included modules: `Platform/Android/ndk-stl-${CMAKE_ANDROID_STL_TYPE}`. Notable invoked helpers: `__android_stl`. Key variables/properties: `__ANDROID_COMPILER_COMMON`, `_ANDROID_STL_TYPES`, `CMAKE_ANDROID_STL_TYPE`, `CMAKE_TRY_COMPILE_PLATFORM_VARIABLES`, `_ANDROID_STL_EXCEPTIONS`, `_ANDROID_STL_RTTI`, `CMAKE_CXX_COMPILE_OBJECT`, `CMAKE_${lang}_STANDARD_INCLUDE_DIRECTORIES`, `_ANDROID_STL_LIBTHUMB`, `_ANDROID_ABI_INIT_CFLAGS`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. It iterates over languages, ABIs, configs, paths, or discovered files to accumulate settings or emit repeated rules. Validation failures stop configuration early with explicit diagnostics when prerequisites or inferred layouts are invalid. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
Direct module dependencies: `Platform/Android/ndk-stl-${CMAKE_ANDROID_STL_TYPE}`. External/runtime dependencies: `Android NDK layout/files`, `target sysroot contents`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Parsing is regex-driven, which makes the module sensitive to small format changes in external files, compiler diagnostics, or metadata stubs. Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
