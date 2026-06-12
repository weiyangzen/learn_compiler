# Research: sources/cmake/Modules/Internal/CMakeCXXLinkerInformation.cmake

## Purpose
This module resolves linker information for the C++ language, combining linker-ID-specific settings, platform overrides, and common linker defaults.

## Important APIs/Data Structures
- Includes `Internal/CMakeCommonLinkerInformation`.
- Uses `CMAKE_CXX_COMPILER_LINKER_ID`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, and `CMAKE_SYSTEM_PROCESSOR`.
- Writes `CMAKE_CXX_LINKER_INFORMATION_LOADED`.

## Control Flow
It loads optional `Linker/<id>-CXX`, then processor-specific `Platform/<system>-<id>-CXX-<processor>`, then `Platform/Linker/<system>-<id>-CXX`, and finally falls back to `Platform/Linker/<system>-CXX`. It then applies common ELF `LINK_WHAT_YOU_USE` defaults and marks the C++ linker information as loaded.

## Dependencies
- Requires linker identification and optional platform/linker modules in the standard CMake module tree.

## Integration Points
- Part of the normal C++ compiler configuration path and affects generated link rules for executable/shared targets.

## Risks
- Missing or mismatched linker/platform modules silently fall through to generic behavior.

## Test/Build Signals
- Success is visible via `CMAKE_CXX_LINKER_INFORMATION_LOADED=1` and any platform-specific linker variables imported by included modules.
