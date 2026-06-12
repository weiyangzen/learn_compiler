# Research: sources/cmake/Modules/Platform/Android/ndk-stl-c++_shared.cmake

## Purpose
Android STL configuration fragment that selects include paths, runtime libraries, and exception/RTTI policy for one NDK STL flavor.

## Important APIs/Data Structures
Defined entry points: macro `__android_stl`. Included modules: `Platform/Android/ndk-stl-c++`. Notable invoked helpers: `__android_stl_cxx`, `__android_stl_lib`.

## Control Flow
Top-level execution mostly assigns cache and platform variables that downstream modules consume during later compiler tests and generator emission.

## Dependencies
Direct module dependencies: `Platform/Android/ndk-stl-c++`. External/runtime dependencies: `Android NDK layout/files`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
