# Research: sources/cmake/Modules/Internal/CMakeHIPLinkerInformation.cmake

## Purpose
This module loads HIP linker settings from linker-ID and platform modules and applies shared linker defaults.

## Important APIs/Data Structures
- Includes `Internal/CMakeCommonLinkerInformation`.
- Inputs: `CMAKE_HIP_COMPILER_LINKER_ID`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, `CMAKE_SYSTEM_PROCESSOR`.
- Output marker: `CMAKE_HIP_LINKER_INFORMATION_LOADED`.

## Control Flow
It conditionally includes linker-ID-specific HIP settings, processor-specific platform settings, system/linker HIP settings, then falls back to generic `Platform/Linker/<system>-HIP`. It ends by applying `_cmake_common_linker_platform_flags(HIP)` and setting the loaded marker.

## Dependencies
- Requires earlier HIP compiler/linker identification.

## Integration Points
- Supports HIP target link rule generation and shared linker analysis features.

## Risks
- Like other language modules, most includes are optional, so generic fallback may mask missing specialized support.

## Test/Build Signals
- Success is visible as `CMAKE_HIP_LINKER_INFORMATION_LOADED=1`.
