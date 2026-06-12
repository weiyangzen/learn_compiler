# Research: sources/cmake/Modules/Platform/Android/ndk-stl-none.cmake

## Purpose
Android STL configuration fragment that selects include paths, runtime libraries, and exception/RTTI policy for one NDK STL flavor.

## Important APIs/Data Structures
Defined entry points: macro `__android_stl`. Key variables/properties: `_ANDROID_STL_NOSTDLIBXX`.

## Control Flow
Top-level execution mostly assigns cache and platform variables that downstream modules consume during later compiler tests and generator emission.

## Dependencies
Dependencies are minimal and mostly limited to CMake built-ins plus whatever shared module is included upstream/downstream.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
