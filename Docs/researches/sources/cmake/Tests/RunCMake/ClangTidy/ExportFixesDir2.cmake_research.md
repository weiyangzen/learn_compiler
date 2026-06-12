# Research: sources/cmake/Tests/RunCMake/ClangTidy/ExportFixesDir2.cmake

## Purpose
This file is a case script in the `ClangTidy` RunCMake suite. It configures targets like `executable:main` so the harness can observe concrete generator behavior.

## Important APIs/Data Structures
The dominant commands are `set`, `enable_language`, `add_executable`, `add_subdirectory`. Important variables or data carriers include `CMAKE_INTERMEDIATE_DIR_STRATEGY`, `CMAKE_C_CLANG_TIDY`, `CMAKE_C_CLANG_TIDY_EXPORT_FIXES_DIR`, `files`. Project-facing entities include `executable:main`.

## Control Flow
The file spans about 9 lines and contains 0 `if()` blocks and 0 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script.

## Dependencies
It depends primarily on built-in CMake commands and the surrounding fixture directory. Adjacent companion files provide expected stdout/stderr/result baselines or post-check scripts. Language enablement, external tools, or generator-specific behavior may also be required depending on the commands present.

## Integration Points
This file participates in the `ClangTidy` RunCMake suite, validating how RunCMake wires `CMAKE_<LANG>_CLANG_TIDY`, launcher interactions, compilation database lookup, and exported fixes handling. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/ClangTidy/RunCMakeTest.cmake`. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from whether the configured commands succeed, fail, or emit the exact diagnostics encoded by sibling `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files.
