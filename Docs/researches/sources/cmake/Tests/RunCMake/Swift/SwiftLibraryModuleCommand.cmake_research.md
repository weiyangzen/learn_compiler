# Research: sources/cmake/Tests/RunCMake/Swift/SwiftLibraryModuleCommand.cmake

## Purpose
Case-specific CMake script for the `Swift` suite. It encodes one scenario that the RunCMake harness configures or executes to validate command semantics, policy behavior, generator output, or toolchain integration.

## Important APIs/Data Structures
- Key CMake commands: `if`, `cmake_policy`, `endif`, `enable_language`, `add_library`, `set_target_properties`, `add_executable`, `add_dependencies`
- Notable variables/properties: `POLICY`, `CMP0157`, `SET`, `NEW`, `STATIC`, `SHARED`, `PROPERTIES`, `CONFIG`, `INSTALL_NAME_DIR`

## Control Flow
- Execution is linear CMake script evaluation across 24 lines. The dominant steps are the commands `if`, `cmake_policy`, `endif`, `enable_language`, `add_library`, `set_target_properties` and any side effects they trigger in configure/build/test phases.

## Dependencies
- It depends on built-in CMake commands and the shared RunCMake contract for expected file naming and per-case binary directories.
- Listed sibling integration files: `RunCMakeTest.cmake`, `CMakeLists.txt`, `SwiftLibraryModuleCommand-check-stdout-darwin.txt`, `SwiftLibraryModuleCommand-check-stdout-windows.txt`, `SwiftLibraryModuleCommand-check-stdout.txt`

## Integration Points
- The primary integration point is the `Swift` suite runner and the shared `RunCMake.cmake` harness semantics.
- Its outputs are consumed via conventional sidecar files (`-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake`) when those files exist for the same case stem.

## Risks
- This test style is brittle to diagnostic wording, generator-specific formatting, and platform/version drift because many assertions match exact output fragments or property values.
- Version- and policy-sensitive behavior can start failing when newer CMake defaults, compilers, or generators shift warnings or feature gates.

## Test/Build Signals
- Build/test signal: file type is `.cmake` with 24 lines and 19 non-empty lines; it participates at configure time unless explicitly executed as a post-build/post-install check.
- Companion golden/check files in the listed subset indicate the expected phase boundaries for this case: `RunCMakeTest.cmake`, `CMakeLists.txt`, `SwiftLibraryModuleCommand-check-stdout-darwin.txt`, `SwiftLibraryModuleCommand-check-stdout-windows.txt`, `SwiftLibraryModuleCommand-check-stdout.txt`
