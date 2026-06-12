# Research: sources/cmake/Tests/RunCMake/ClangTidy/export_fixes_subdir/CMakeLists.txt

## Purpose
This file is a CMake project fixture inside the `ClangTidy` RunCMake suite. It defines test targets such as `executable:subdir` to give the harness concrete configure or build behavior to inspect.

## Important APIs/Data Structures
The dominant commands are `add_executable`. Project-facing entities include `executable:subdir`.

## Control Flow
The file spans about 2 lines and contains 0 `if()` blocks and 0 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script.

## Dependencies
It depends primarily on built-in CMake commands and the surrounding fixture directory. The case is self-contained except for the shared harness and the generator/toolchain it exercises.

## Integration Points
This file participates in the `ClangTidy` RunCMake suite, validating how RunCMake wires `CMAKE_<LANG>_CLANG_TIDY`, launcher interactions, compilation database lookup, and exported fixes handling. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from configure success, target creation, and any assertions the harness applies after running the case.
