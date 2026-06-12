# Research: sources/cmake/Tests/RunCMake/list/SORT-COMPARATOR-NotStrictWeakLate.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `list` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for the `list()` command, especially error handling and option parsing for FILTER, JOIN, SUBLIST, TRANSFORM, SORT, PREPEND, and POP operations.

## Important APIs/Data Structures
Primary commands: `function()`, `string()`, `if()`, `set()`, `else()`, `endif()`, `endfunction()`, `list()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `function()` -> `string()` -> `if()` -> `set()` -> `else()` -> `if()` -> `set()` -> `else()`. It also contains conditional branches via `if()`, defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `list` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `SORT-COMPARATOR-NotStrictWeakLate-result.txt`, `SORT-COMPARATOR-NotStrictWeakLate-stderr.txt`. The listed suite harness invokes this case via `run_cmake(SORT-COMPARATOR-NotStrictWeakLate)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch.

## Test/Build Signals
## Test/build signals
expected output captured by `SORT-COMPARATOR-NotStrictWeakLate-result.txt`; expected output captured by `SORT-COMPARATOR-NotStrictWeakLate-stderr.txt`; suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
