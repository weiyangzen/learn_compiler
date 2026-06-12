# Research: sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-check.cmake

## Purpose
Validates a previously configured or built case by asserting on generated files, marks, or emitted output. RunCMake suite for CMAKE_CROSSCOMPILING_EMULATOR behavior in add_test(), custom commands/targets, and try_run(). Representative cases: CrosscompilingEmulatorProperty, TryRun, ${case}, ${case}-build, ${case}-test, EnvCrossCompilingEmulator.

## Important APIs/Data Structures
- Key CMake commands: `set`, `if`, `file`, `else`, `return`, `endif`, `message`.
- Important state variables: `testfile`, `RunCMake_TEST_FAILED`, `error_details`.
- Embedded file/fixture references: `/CTestTestfile.cmake`, `CTestTestfile.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Touches sibling fixtures or expected-output files: `/CTestTestfile.cmake`, `CTestTestfile.cmake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `add_executable`, `return`, `add_test`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-NEW-check.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-NEW-test-stdout.txt`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-NEW.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-OLD-check.cmake`, `sources/cmake/Tests/RunCMake/CrosscompilingEmulator/AddTest-CMP0158-OLD-test-stdout.txt`, indicating a configure/build/output assertion pipeline.
- Lives under the `CrosscompilingEmulator` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Assertions are often exact-string or exact-file-shape checks, which can be brittle across generators and platform path formatting.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- The filename indicates it is an assertion script consumed after a build or test step.
- Local fixture references (/CTestTestfile.cmake, CTestTestfile.cmake) show which generated or source artifacts the test expects to exist.
