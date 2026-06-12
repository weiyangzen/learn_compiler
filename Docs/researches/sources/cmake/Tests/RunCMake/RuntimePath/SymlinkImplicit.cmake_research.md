# Research: sources/cmake/Tests/RunCMake/RuntimePath/SymlinkImplicit.cmake

## Purpose
Case-specific CMake script for the `RuntimePath` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`, `file`, `execute_process`, `add_library`, `list`, `set_property`, `add_executable`, `target_link_libraries`
- Notable variables/properties: `CMAKE_CURRENT_BINARY_DIR`, `MAKE_DIRECTORY`, `COMMAND`, `CMAKE_COMMAND`, `SHARED`, `APPEND`, `CMAKE_C_IMPLICIT_LINK_DIRECTORIES`, `TARGET`, `PROPERTY`, `LIBRARY_OUTPUT_DIRECTORY`, `RUNTIME_OUTPUT_DIRECTORY`, `BUILD_RPATH`

## Control Flow
- Execution is linear CMake script evaluation across 17 lines. The dominant steps are the commands `enable_language`, `set`, `file`, `execute_process`, `add_library`, `list` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `SymlinkImplicitCheck-result.txt`, `SymlinkImplicitCheck-stderr.txt`, `SymlinkImplicitCheck.cmake`

## Integration Points
- The primary integration point is the `RuntimePath` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 17 lines and 14 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `SymlinkImplicitCheck-result.txt`, `SymlinkImplicitCheck-stderr.txt`, `SymlinkImplicitCheck.cmake`
