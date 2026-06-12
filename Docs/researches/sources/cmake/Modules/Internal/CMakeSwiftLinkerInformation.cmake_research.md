# Research: sources/cmake/Modules/Internal/CMakeSwiftLinkerInformation.cmake

## Purpose
This module resolves Swift linker settings from linker-ID and platform modules and applies shared linker feature defaults.

## Important APIs/Data Structures
- Includes `Internal/CMakeCommonLinkerInformation`.
- Inputs: `CMAKE_Swift_COMPILER_LINKER_ID`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, `CMAKE_SYSTEM_PROCESSOR`.
- Output flag: `CMAKE_Swift_LINKER_INFORMATION_LOADED`.

## Control Flow
It optionally includes `Linker/<id>-Swift`, then processor-specific and system/linker platform modules for Swift, falls back to `Platform/Linker/<system>-Swift`, applies common linker flags, and marks the Swift linker info as loaded.

## Dependencies
- Requires Swift linker identification and optional supporting modules.

## Integration Points
- Used by Swift language enablement and target link rule generation.

## Risks
- The system/linker include path uses `${CMAKE_C_COMPILER_LINKER_ID}` rather than `${CMAKE_Swift_COMPILER_LINKER_ID}`, which is unusual and could lead to wrong module selection when Swift and C use different linkers.
- Optional includes mean missing specialization may degrade to generic behavior silently.

## Test/Build Signals
- `CMAKE_Swift_LINKER_INFORMATION_LOADED=1` is the direct completion signal.
