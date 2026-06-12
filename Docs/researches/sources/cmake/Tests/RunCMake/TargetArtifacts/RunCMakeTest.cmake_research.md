# Research: sources/cmake/Tests/RunCMake/TargetArtifacts/RunCMakeTest.cmake

## Purpose
Entry-point driver for the `TargetArtifacts` RunCMake suite. It selects scenarios, sets generator- or platform-specific options, and invokes the shared harness for configure/build/check phases.

## Important APIs/Data Structures
- Key CMake commands: `include`, `function`, `set`, `if`, `else`, `endif`, `run_cmake`, `run_cmake_command`, `endfunction`, `run_cmake_and_verify_after_build`
- Notable variables/properties: `DCMAKE_CONFIGURATION_TYPES`, `DCMAKE_BUILD_TYPE`, `CMAKE_COMMAND`, `NOT`, `CMAKE_SYSTEM_NAME`, `STREQUAL`, `AIX`, `DLL`, `SOVERSION`

## Control Flow
- Execution is linear CMake script evaluation across 19 lines. The dominant steps are the commands `include`, `function`, `set`, `if`, `else`, `endif` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `RunCMake`
- Listed sibling integration files: `CMakeLists.txt`

## Integration Points
- The primary integration point is the `TargetArtifacts` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 19 lines and 17 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `CMakeLists.txt`
