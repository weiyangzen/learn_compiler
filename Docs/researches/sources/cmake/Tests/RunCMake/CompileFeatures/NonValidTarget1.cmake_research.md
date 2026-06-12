# Research: sources/cmake/Tests/RunCMake/CompileFeatures/NonValidTarget1.cmake

## Purpose
This file is a case script in the `CompileFeatures` RunCMake suite. It configures targets like `custom_command:OUTPUT`, `library:empty` so the harness can observe concrete generator behavior.

## Important APIs/Data Structures
The dominant commands are `set`, `if`, `endif`, `else`, `add_custom_command`, `add_library`. Important variables or data carriers include `genexvar`, `expected_result`. Project-facing entities include `custom_command:OUTPUT`, `library:empty`.

## Control Flow
The file spans about 18 lines and contains 2 `if()` blocks and 0 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script.

## Dependencies
It depends primarily on built-in CMake commands and the surrounding fixture directory. Adjacent companion files provide expected stdout/stderr/result baselines or post-check scripts. Language enablement, external tools, or generator-specific behavior may also be required depending on the commands present.

## Integration Points
This file participates in the `CompileFeatures` RunCMake suite, probing language-standard negotiation, feature validation, policy CMP0128 behavior, and feature-cycle diagnostics. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CompileFeatures/RunCMakeTest.cmake`. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from whether the configured commands succeed, fail, or emit the exact diagnostics encoded by sibling `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files.
