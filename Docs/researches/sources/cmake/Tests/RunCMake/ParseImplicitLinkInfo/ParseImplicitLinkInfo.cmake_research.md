# Research: sources/cmake/Tests/RunCMake/ParseImplicitLinkInfo/ParseImplicitLinkInfo.cmake

## Purpose
Case-specific CMake script for the `ParseImplicitLinkInfo` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `set`, `if`, `list`, `else`, `endif`, `include`, `function`, `unset`, `file`, `string`, `foreach`, `endforeach`
- Notable variables/properties: `CXX`, `GNU`, `PGI`, `NVHPC`, `CUDA`, `NVIDIA`, `CLANG`, `GCC`, `MSVC`, `CMAKE_HOST_WIN32`, `FILTER`, `EXCLUDE`

## Control Flow
- Execution is linear CMake script evaluation across 221 lines. The dominant steps are the commands `set`, `if`, `list`, `else`, `endif`, `include` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Direct includes/modules referenced: `${CMAKE_ROOT}/Modules/CMakeParseImplicitLinkInfo.cmake`, `${CMAKE_ROOT}/Modules/CMakeParseLibraryArchitecture.cmake`, `${CMAKE_ROOT}/Modules/Internal/CMakeNVCCParseImplicitInfo.cmake`, `${CMAKE_ROOT}/Modules/Internal/CMakeCUDAFilterImplicitLibs.cmake`
- Listed sibling integration files: `RunCMakeTest.cmake`

## Integration Points
- The primary integration point is the `ParseImplicitLinkInfo` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 221 lines and 208 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`
