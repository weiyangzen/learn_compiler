# Research: sources/cmake/Tests/RunCMake/CompileWarningAsError/WerrorOn.cmake

## Purpose
This file is a case script in the `CompileWarningAsError` RunCMake suite. It configures targets like `executable:WerrorOn` so the harness can observe concrete generator behavior.

## Important APIs/Data Structures
The dominant commands are `if`, `endif`, `add_executable`, `enable_language`, `include`, `get_warning_options`. Important variables or data carriers include `FILENAME`. Project-facing entities include `executable:WerrorOn`.

## Control Flow
The file spans about 18 lines and contains 2 `if()` blocks and 0 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script.

## Dependencies
It depends on `WarningAsErrorOptions.cmake`. Adjacent companion files provide expected stdout/stderr/result baselines or post-check scripts. Language enablement, external tools, or generator-specific behavior may also be required depending on the commands present.

## Integration Points
This file participates in the `CompileWarningAsError` RunCMake suite, verifying `COMPILE_WARNING_AS_ERROR` behavior across languages and ignore modes. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CompileWarningAsError/RunCMakeTest.cmake`. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from whether the configured commands succeed, fail, or emit the exact diagnostics encoded by sibling `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files.
