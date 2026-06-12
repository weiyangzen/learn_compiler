# Research: sources/cmake/Modules/Internal/CMakeCLinkerInformation.cmake

## Purpose
This module loads linker-specific and platform-specific linker configuration for the C language and applies common linker feature flags.

## Important APIs/Data Structures
- Includes `Internal/CMakeCommonLinkerInformation`.
- Key inputs: `CMAKE_C_COMPILER_LINKER_ID`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, `CMAKE_SYSTEM_PROCESSOR`.
- Optional include chain: `Linker/<id>-C`, processor-specific `Platform/...-C-<processor>`, and `Platform/Linker/...`.
- Output marker: `CMAKE_C_LINKER_INFORMATION_LOADED`.

## Control Flow
It first loads common linker helpers, then conditionally includes linker-ID and platform modules in increasing generality. If no linker-specific platform file reports success, it falls back to `Platform/Linker/<system>-C`. Before finishing it applies `_cmake_common_linker_platform_flags(C)` so ELF targets get `LINK_WHAT_YOU_USE` defaults.

## Dependencies
- Requires linker ID discovery to have populated `CMAKE_C_COMPILER_LINKER_ID`.
- Depends on optional modules under `Modules/Linker` and `Modules/Platform/Linker`.

## Integration Points
- Part of the standard C compiler/linker configuration path.
- The loaded variables feed target link command construction and diagnostics such as `LINK_WHAT_YOU_USE`.

## Risks
- Optional includes make missing platform support easy to miss until later link failures.
- The resulting configuration depends on consistent naming between linker ID and module filenames.

## Test/Build Signals
- `CMAKE_C_LINKER_INFORMATION_LOADED=1` is the direct signal.
- On ELF platforms, `CMAKE_C_LINK_WHAT_YOU_USE_FLAG` and `CMAKE_LINK_WHAT_YOU_USE_CHECK` should be available unless already preset.
