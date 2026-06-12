# Research: sources/cmake/Tests/RunCMake/TargetArtifacts/OutputDirs.cmake

## Purpose
Case-specific CMake script for the `TargetArtifacts` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `if`, `set`, `else`, `endif`, `add_executable`, `add_library`, `add_custom_target`, `add_dependencies`
- Notable variables/properties: `CMAKE_IMPORT_LIBRARY_SUFFIX`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY`, `CMAKE_CURRENT_BINARY_DIR`, `CONFIG`, `STREQUAL`, `TARGET_PROPERTY`, `TYPE`, `SHARED_LIBRARY`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY`, `CMAKE_ARCHIVE_OUTPUT_DIRECTORY`, `STATIC_LIBRARY`, `SHARED`

## Control Flow
- Execution is linear CMake script evaluation across 27 lines. The dominant steps are the commands `enable_language`, `if`, `set`, `else`, `endif`, `add_executable` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`

## Integration Points
- The primary integration point is the `TargetArtifacts` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 27 lines and 22 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`
