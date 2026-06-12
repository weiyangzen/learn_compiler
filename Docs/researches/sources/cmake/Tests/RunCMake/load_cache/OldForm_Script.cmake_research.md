# Research: sources/cmake/Tests/RunCMake/load_cache/OldForm_Script.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `load_cache` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `load_cache()` script and project behavior, including old and new invocation forms.

## Important APIs/Data Structures
Primary commands: `load_cache()`, `if()`, `message()`, `endif()`. Notable variables/properties: `RunCMake_BINARY_DIR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `load_cache()` -> `if()` -> `message()` -> `endif()` -> `if()` -> `message()` -> `endif()` -> `if()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `load_cache` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `OldForm_Script-result.txt`, `OldForm_Script-stderr.txt`. The listed suite harness invokes this case via `run_cmake_command(OldForm_Script)` semantics. Textual references from other listed files include `RunCMakeTest.cmake`.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
expected output captured by `OldForm_Script-result.txt`; expected output captured by `OldForm_Script-stderr.txt`; suite entry wired through `run_cmake_command` in `RunCMakeTest.cmake`.
