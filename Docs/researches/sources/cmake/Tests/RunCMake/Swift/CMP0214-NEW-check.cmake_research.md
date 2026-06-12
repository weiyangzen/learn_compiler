# Research: sources/cmake/Tests/RunCMake/Swift/CMP0214-NEW-check.cmake

## Purpose
Helper/verification script for the `Swift` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `if`, `set`, `else`, `endif`, `file`, `string`
- Notable variables/properties: `READ`, `CMP0157`, `NEW`, `CMAKE_SHARED_LINKER_FLAGS`, `CMP0214`, `NOT`, `MATCHES`, `LINK_FLAGS`, `APPEND`, `CMAKE_EXE_LINKER_FLAGS`

## Control Flow
- Execution is linear CMake script evaluation across 17 lines. The dominant steps are the commands `if`, `set`, `else`, `endif`, `file`, `string` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `CMP0214-NEW-CMP0157-OLD-check.cmake`, `CMP0214-NEW-CMP0157-OLD.cmake`, `CMP0214-NEW.cmake`

## Integration Points
- The primary integration point is the `Swift` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 17 lines and 15 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `CMP0214-NEW-CMP0157-OLD-check.cmake`, `CMP0214-NEW-CMP0157-OLD.cmake`, `CMP0214-NEW.cmake`
