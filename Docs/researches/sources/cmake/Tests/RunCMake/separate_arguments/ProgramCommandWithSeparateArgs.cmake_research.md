# Research: sources/cmake/Tests/RunCMake/separate_arguments/ProgramCommandWithSeparateArgs.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `separate_arguments` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `separate_arguments()` parsing modes for plain, native, program, Unix, and Windows command lines.

## Important APIs/Data Structures
Primary commands: `separate_arguments()`, `if()`, `message()`, `endif()`, `get_filename_component()`, `cmake_path()`, `set()`, `list()`. Notable variables/properties: `CMAKE_COMMAND`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `separate_arguments()` -> `if()` -> `message()` -> `endif()` -> `get_filename_component()` -> `cmake_path()` -> `set()` -> `separate_arguments()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `separate_arguments` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
The listed suite harness invokes this case via `run_cmake(ProgramCommandWithSeparateArgs)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
