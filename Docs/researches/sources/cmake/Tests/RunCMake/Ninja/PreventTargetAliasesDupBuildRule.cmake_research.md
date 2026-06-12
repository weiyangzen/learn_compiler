# Research: sources/cmake/Tests/RunCMake/Ninja/PreventTargetAliasesDupBuildRule.cmake

## Purpose
This file defines the `PreventTargetAliasesDupBuildRule` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise prevent target aliases dup build rule, usually by emitting generator state that sibling check or output fixtures validate. The case body is 40 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `set`, `file`, `add_executable`, `set_target_properties`, `add_custom_command`, `add_custom_target`.
- Declared build objects: targets `${application_target}`, `Configure${application_name}Launcher`; outputs `${configured_launcher_executable}`.
- Important state variables: `input_launcher_executable`, `application_target`, `application_name`, `executable_name`, `configured_launcher_executable`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `set` -> `file` -> `add_executable` -> `set_target_properties` -> `add_custom_command` -> `add_custom_target`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/hello.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Explicit references from other listed files come from `sources/cmake/Tests/RunCMake/Ninja/PreventConfigureFileDupBuildRule.cmake`, `sources/cmake/Tests/RunCMake/Ninja/SubDirConfigureFileDup/CMakeLists.txt`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/hello.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Configured targets: `${application_target}`, `Configure${application_name}Launcher`.
- Generated outputs named in the script: `${configured_launcher_executable}`.
