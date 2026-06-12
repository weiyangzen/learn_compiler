# Research: sources/cmake/Tests/RunCMake/TargetObjects/NoTarget.cmake

## Purpose
Case-specific CMake script for the `TargetObjects` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `add_library`, `target_sources`, `file`, `install`
- Notable variables/properties: `INTERFACE`, `TARGET_OBJECTS`, `GENERATE`, `OUTPUT`, `CMAKE_CURRENT_BINARY_DIR`, `CONTENT`, `TARGET_PROPERTY`, `INTERFACE_SOURCES`, `FILES`, `DESTINATION`

## Control Flow
- Execution is linear CMake script evaluation across 7 lines. The dominant steps are the commands `add_library`, `target_sources`, `file`, `install` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `NoTarget-result.txt`, `NoTarget-stderr.txt`

## Integration Points
- The primary integration point is the `TargetObjects` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 7 lines and 5 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `NoTarget-result.txt`, `NoTarget-stderr.txt`
