# Research: sources/cmake/Tests/RunCMake/Ninja/CustomCommandDepfileAsByproduct.cmake

## Purpose
This file defines the `CustomCommandDepfileAsByproduct` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise custom command depfile as byproduct, usually by emitting generator state that sibling check or output fixtures validate. The case body is 24 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `add_custom_command`, `add_custom_target`, `include`.
- Declared build objects: targets `copy`; outputs `hello.copy.c`, `hello.copy2.c`.
- Included modules/scripts: `CheckNoPrefixSubDir.cmake`.

## Control Flow
The case configures its behavior through the top-level sequence `add_custom_command` -> `add_custom_target` -> `include`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `CheckNoPrefixSubDir.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/hello.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/Ninja/CustomCommandDepfileAsByproduct-check.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/hello.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Configured targets: `copy`.
- Generated outputs named in the script: `hello.copy.c`, `hello.copy2.c`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/Ninja/CustomCommandDepfileAsByproduct-check.cmake`.
