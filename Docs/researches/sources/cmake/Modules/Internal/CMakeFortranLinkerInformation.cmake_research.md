# Research: sources/cmake/Modules/Internal/CMakeFortranLinkerInformation.cmake

## Purpose
This module resolves Fortran linker configuration by loading linker-ID and platform-specific modules and then applying common linker defaults.

## Important APIs/Data Structures
- Includes `Internal/CMakeCommonLinkerInformation`.
- Inputs: `CMAKE_Fortran_COMPILER_LINKER_ID`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, `CMAKE_SYSTEM_PROCESSOR`.
- Output flag: `CMAKE_Fortran_LINKER_INFORMATION_LOADED`.

## Control Flow
The structure mirrors the C and C++ variants: include linker-ID-specific module, optionally include processor-specific platform module, optionally include system/linker module, fall back to generic `Platform/Linker/<system>-Fortran`, then apply `_cmake_common_linker_platform_flags(Fortran)`.

## Dependencies
- Depends on prior linker detection and the presence of optional platform/linker modules.

## Integration Points
- Used during Fortran language enablement to populate link behavior and defaults.

## Risks
- Optional includes can hide missing platform support until link time.

## Test/Build Signals
- `CMAKE_Fortran_LINKER_INFORMATION_LOADED=1` is the direct completion signal.
