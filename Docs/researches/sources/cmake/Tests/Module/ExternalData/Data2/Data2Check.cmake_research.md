# Research: sources/cmake/Tests/Module/ExternalData/Data2/Data2Check.cmake

## Purpose
Supplies supporting CMake script logic for `sources/cmake/Tests/Module/ExternalData/Data2/Data2Check.cmake` within the surrounding test directory.

## Important APIs/Data Structures
- Primary surface area is the sequence of CMake commands in this file rather than reusable functions or data structures.

## Control Flow
- Execution is declarative and proceeds in file order through commands such as `foreach`, `file`, `if`, `message`, `endif`, `endforeach`, `string`.
- Conditional blocks and loops gate language-specific setup, per-config properties, or optional subtests.

## Dependencies
- Depends primarily on built-in CMake commands and the generator/toolchain behavior exercised by the surrounding test.

## Integration Points
- Integrates at configure time by mutating directory or cache state that sibling test scripts consume later.

## Risks
- Failure reporting depends on nested configure/build probes, so diagnosing regressions may require inspecting generated temporary projects and captured output variables.

## Test/Build Signals
- The script includes explicit verification hooks or error paths that turn behavioral mismatches into configure/test failures.
