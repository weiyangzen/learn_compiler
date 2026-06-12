# Research: sources/cmake/Modules/Platform/Android.cmake

## Purpose
Android platform module that layers Linux defaults with Android-specific search, soname, RPATH, and NDK hook behavior.

## Important APIs/Data Structures
Included modules: `${CMAKE_ANDROID_NDK}/build/cmake/hooks/pre/Android.cmake OPTIONAL`, `Platform/Linux`, `${CMAKE_ANDROID_NDK}/build/cmake/hooks/post/Android.cmake OPTIONAL`. Key variables/properties: `CMAKE_PLATFORM_NO_VERSIONED_SONAME`, `CMAKE_SHARED_LIBRARY_RUNTIME_C_FLAG`, `CMAKE_LINK_LIBRARY_FLAG`, `CMAKE_ANDROID_NDK_VERSION`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
Direct module dependencies: `${CMAKE_ANDROID_NDK}/build/cmake/hooks/pre/Android.cmake OPTIONAL`, `Platform/Linux`, `${CMAKE_ANDROID_NDK}/build/cmake/hooks/post/Android.cmake OPTIONAL`. External/runtime dependencies: `Android NDK layout/files`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
Most validation is indirect: later compiler/link steps, find logic, or generated link commands reveal whether the configured variables are correct.
