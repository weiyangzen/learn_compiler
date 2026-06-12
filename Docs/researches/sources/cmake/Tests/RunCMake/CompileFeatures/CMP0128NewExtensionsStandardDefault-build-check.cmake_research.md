# Research: sources/cmake/Tests/RunCMake/CompileFeatures/CMP0128NewExtensionsStandardDefault-build-check.cmake

## Purpose
This file is a post-run assertion script for the `CMP0128NewExtensionsStandardDefault` case in `CompileFeatures`. Its main purpose is to inspect generated files, build graphs, or command outputs after the primary configure/build step has completed.

## Important APIs/Data Structures
The dominant commands are `if`, `set`, `endif`, `foreach`, `string`, `break`. Important variables or data carriers include `found`, `RunCMake_TEST_FAILED`.

## Control Flow
The file spans about 13 lines and contains 2 `if()` blocks and 1 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script. Most of the control flow is data-driven through variables passed to shared RunCMake helpers.

## Dependencies
It depends primarily on built-in CMake commands and the surrounding fixture directory. Adjacent companion files provide expected stdout/stderr/result baselines or post-check scripts.

## Integration Points
This file participates in the `CompileFeatures` RunCMake suite, probing language-standard negotiation, feature validation, policy CMP0128 behavior, and feature-cycle diagnostics. Companion fixtures in the same directory include `sources/cmake/Tests/RunCMake/CompileFeatures/CMP0128NewExtensionsStandardDefault.cmake`, `sources/cmake/Tests/RunCMake/CompileFeatures/RunCMakeTest.cmake`. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from whether the configured commands succeed, fail, or emit the exact diagnostics encoded by sibling `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files. When the file is a `*-check.cmake` helper, the pass/fail signal is the script’s explicit file-system or content assertions.
