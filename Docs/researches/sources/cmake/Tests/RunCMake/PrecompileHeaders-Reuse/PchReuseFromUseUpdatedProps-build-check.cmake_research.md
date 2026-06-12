# Research: sources/cmake/Tests/RunCMake/PrecompileHeaders-Reuse/PchReuseFromUseUpdatedProps-build-check.cmake

## Purpose
Helper/verification script for the `PrecompileHeaders-Reuse` suite. It inspects generated files, target properties, package artifacts, or cache state after configure/build/install steps and turns mismatches into explicit CMake errors.

## Important APIs/Data Structures
- Key CMake commands: `if`, `find_file`, `list`, `endif`
- Notable variables/properties: `MSVC`, `NAMES`, `PATHS`, `PATH_SUFFIXES`, `NOT`, `EXISTS`, `APPEND`, `PDB`, `AND`

## Control Flow
- Execution is linear CMake script evaluation across 16 lines. The dominant steps are the commands `if`, `find_file`, `list`, `endif` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `PchReuseFromUseUpdatedProps-build-stderr.txt`, `PchReuseFromUseUpdatedProps.cmake`

## Integration Points
- The primary integration point is the `PrecompileHeaders-Reuse` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 16 lines and 15 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `PchReuseFromUseUpdatedProps-build-stderr.txt`, `PchReuseFromUseUpdatedProps.cmake`
