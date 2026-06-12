# Research: sources/cmake/Modules/Platform/Android-GNU.cmake

## Purpose
Module whose local job is centered on `if(__ANDROID_COMPILER_GNU)` within the CMake platform/configuration pipeline.

## Important APIs/Data Structures
Defined entry points: macro `__android_compiler_gnu`, macro `__android_compiler_gnu`, macro `__android_compiler_gnu`. Included modules: `Platform/Android-Common`, `Platform/Android/abi-${CMAKE_ANDROID_ARCH_ABI}-GNU`. Notable invoked helpers: `__android_compiler_common`. Key variables/properties: `__ANDROID_COMPILER_GNU`.

## Control Flow
Execution is branch-heavy and gates behavior on platform, compiler family, generator, or cache variables. Several early-return paths short-circuit when the module is irrelevant for the active host/platform/toolchain combination.

## Dependencies
Direct module dependencies: `Platform/Android-Common`, `Platform/Android/abi-${CMAKE_ANDROID_ARCH_ABI}-GNU`.

## Integration Points
It participates in CMake’s platform loading pipeline, typically through `CMakeDetermineSystem`, `CMakeSystemSpecificInitialize`, compiler modules, or language-specific platform includes.

## Risks
Android support is tightly coupled to historical NDK layouts and ABI tables, so stale assumptions can mis-detect toolchains or sysroots.

## Test/Build Signals
This file is mostly declarative, so the main build signal is whether downstream modules can include it without policy, variable, or command errors.
