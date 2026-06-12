# Research: sources/cmake/Modules/Platform/Android/ndk-stl-c++.cmake

## Purpose
Android STL configuration fragment that selects include paths, runtime libraries, and exception/RTTI policy for one NDK STL flavor.

## Important APIs/Data Structures
Defined entry points: macro `__android_stl_cxx`. Notable invoked helpers: `__android_stl_inc`, `__android_stl_lib`. Key variables/properties: `_ANDROID_STL_RTTI`, `_ANDROID_STL_EXCEPTIONS`, `_ANDROID_STL_NOSTDLIBXX`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables.

## Dependencies
External/runtime dependencies: `Android NDK layout/files`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
