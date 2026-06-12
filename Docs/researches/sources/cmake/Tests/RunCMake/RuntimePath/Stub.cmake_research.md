# Research: sources/cmake/Tests/RunCMake/RuntimePath/Stub.cmake

## Purpose
Case-specific CMake script for the `RuntimePath` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`, `if`, `else`, `endif`, `add_library`, `set_target_properties`, `add_custom_target`, `add_dependencies`, `set_property`, `target_link_libraries`, `add_executable`
- Notable variables/properties: `CMAKE_AIX_SHARED_LIBRARY_ARCHIVE`, `CMAKE_SYSTEM_NAME`, `STREQUAL`, `AIX`, `CMAKE_SHARED_LIBRARY_ARCHIVE_SUFFIX`, `TARGET_LINKER_FILE`, `CMAKE_SHARED_LIBRARY_SUFFIX`, `TARGET_SONAME_FILE`, `SHARED`, `PROPERTIES`, `SOVERSION`, `LIBRARY_OUTPUT_DIRECTORY`

## Control Flow
- Execution is linear CMake script evaluation across 35 lines. The dominant steps are the commands `enable_language`, `set`, `if`, `else`, `endif`, `add_library` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `Stub-fail-result.txt`, `Stub-fail-stderr.txt`, `Stub.c`, `StubExe.c`

## Integration Points
- The primary integration point is the `RuntimePath` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 35 lines and 29 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `Stub-fail-result.txt`, `Stub-fail-stderr.txt`
