# Research: sources/cmake/Tests/RunCMake/ToolchainFile/CallEnableLanguage.cmake

## Purpose
Case-specific CMake script for the `ToolchainFile` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- The file is tiny and relies more on command invocation ordering than on reusable APIs; its main interface is the set of arguments passed to built-in CMake commands.

## Control Flow
- Execution is linear and declarative. The file’s effect comes from variable assignments and the built-in parser semantics rather than branching logic.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `CallEnableLanguage-result.txt`, `CallEnableLanguage-stderr.txt`, `CallEnableLanguage-toolchain.cmake`

## Integration Points
- The primary integration point is the `ToolchainFile` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 0 lines and 0 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `CallEnableLanguage-result.txt`, `CallEnableLanguage-stderr.txt`, `CallEnableLanguage-toolchain.cmake`
