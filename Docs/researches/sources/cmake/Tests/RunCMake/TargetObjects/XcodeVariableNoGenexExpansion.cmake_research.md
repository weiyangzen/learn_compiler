# Research: sources/cmake/Tests/RunCMake/TargetObjects/XcodeVariableNoGenexExpansion.cmake

## Purpose
Case-specific CMake script for the `TargetObjects` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `add_library`, `set_target_properties`, `file`
- Notable variables/properties: `OBJECT`, `IMPORTED`, `PROPERTIES`, `IMPORTED_OBJECTS`, `CMAKE_CURRENT_BINARY_DIR`, `CURRENT_ARCH`, `GENERATE`, `OUTPUT`, `CONTENT`, `TARGET_OBJECTS`

## Control Flow
- Execution is linear CMake script evaluation across 12 lines. The dominant steps are the commands `add_library`, `set_target_properties`, `file` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `XcodeVariableNoGenexExpansion-result.txt`, `XcodeVariableNoGenexExpansion-stderr.txt`

## Integration Points
- The primary integration point is the `TargetObjects` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 12 lines and 10 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `XcodeVariableNoGenexExpansion-result.txt`, `XcodeVariableNoGenexExpansion-stderr.txt`
