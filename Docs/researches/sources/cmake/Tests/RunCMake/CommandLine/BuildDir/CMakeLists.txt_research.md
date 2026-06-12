# Research: sources/cmake/Tests/RunCMake/CommandLine/BuildDir/CMakeLists.txt

## Purpose
This file is a CMake project fixture inside the `CommandLine` RunCMake suite. It defines test targets such as `custom_command:OUTPUT`, `custom_target:CustomTarget`, `custom_target:CustomTarget2`, `custom_target:CustomTarget3`, `custom_target:CustomTargetFail` to give the harness concrete configure or build behavior to inspect.

## Important APIs/Data Structures
The dominant commands are `add_custom_target`, `add_custom_command`. Project-facing entities include `custom_command:OUTPUT`, `custom_target:CustomTarget`, `custom_target:CustomTarget2`, `custom_target:CustomTarget3`, `custom_target:CustomTargetFail`.

## Control Flow
The file spans about 20 lines and contains 0 `if()` blocks and 0 loops. Execution is mostly declarative unless the harness imports and evaluates it as a script.

## Dependencies
It depends primarily on built-in CMake commands and the surrounding fixture directory. The case is self-contained except for the shared harness and the generator/toolchain it exercises. Language enablement, external tools, or generator-specific behavior may also be required depending on the commands present.

## Integration Points
This file participates in the `CommandLine` RunCMake suite, covering core `cmake` command-line parsing, `--build`/`--install` frontends, tracing, environment handling, version JSON, and `-E` helper subcommands. The file is consumed either directly by `RunCMakeTest.cmake` or indirectly through a companion check/output fixture that shares the same case stem.

## Risks
These small case scripts are intentionally brittle: even minor wording, policy, or graph-shape changes can require coordinated updates to sibling golden files. Generator- and platform-conditional branches raise the risk of silently diverging behavior across environments, especially when a case reuses a build tree or inspects implementation details.

## Test/Build Signals
Key build signals come from configure success, target creation, and any assertions the harness applies after running the case.
