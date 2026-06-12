# Research: sources/cmake/Modules/Internal/CMakeCUDALinkerInformation.cmake

## Purpose
This module loads linker-specific and platform-specific linker settings for CUDA and applies common linker feature flags.

## Important APIs/Data Structures
- Includes `Internal/CMakeCommonLinkerInformation`.
- Inputs: `CMAKE_CUDA_COMPILER_LINKER_ID`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, `CMAKE_SYSTEM_PROCESSOR`.
- Optional include chain mirrors other language modules but uses the `CUDA` suffix.
- Output marker: `CMAKE_CUDA_LINKER_INFORMATION_LOADED`.

## Control Flow
The module optionally loads a linker-ID-specific CUDA linker file, then a processor-specific platform file, then a system/linker CUDA platform file, and finally falls back to a generic `Platform/Linker/<system>-CUDA` include if none reported success. It calls `_cmake_common_linker_platform_flags(CUDA)` before setting the loaded flag.

## Dependencies
- Depends on prior linker ID detection and optional platform/linker modules.

## Integration Points
- Feeds CUDA link rule generation and shared linker feature defaults used across languages.

## Risks
- Optional includes mean partial platform support may only become visible later during linking.

## Test/Build Signals
- `CMAKE_CUDA_LINKER_INFORMATION_LOADED=1` indicates the module completed.
