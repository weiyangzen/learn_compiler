# Research: sources/cmake/Tests/RunCMake/ctest_test/TestOutputTruncation_bad-check.cmake

## Purpose
Post-run assertion script for the `TestOutputTruncation_bad` case in `ctest_test`. It reads generated files or captured output and applies content-level checks that are too specific for plain stdout/stderr snapshots alone.

## Important APIs/Data Structures
- Key CMake commands: file, if, set, endif.
- No local helper functions are defined in this file.
- Case artifact set keyed by the `TestOutputTruncation_bad` stem: TestOutputTruncation_bad-check.cmake, TestOutputTruncation_bad-result.txt, TestOutputTruncation_bad-stderr.txt.

## Control Flow
- Evaluates top to bottom as a normal CMake script, so variable assignment order and command side effects define the observable behavior.

## Dependencies
- Depends on standard CMake script evaluation plus any modules, helper binaries, or generated files referenced by command arguments.
- Usually reached from sibling driver `RunCMakeTest.cmake` through a matching case name.

## Integration Points
- Integrated into the `ctest_test` regression suite via file naming and the surrounding RunCMake harness.
- Any files it reads or writes become part of the test oracle consumed by paired fixture files or check scripts.

## Risks
- These scripts are highly contract-driven: small message, policy, or variable-precedence changes can flip expected results.
- Platform conditionals and path-sensitive logic can make behavior diverge across generators and host OSes.

## Test/Build Signals
- Uses 4 distinct top-level CMake command names in this file.
- A dedicated script file in RunCMake usually means the case verifies parser, policy, or runtime behavior rather than only a return code.
