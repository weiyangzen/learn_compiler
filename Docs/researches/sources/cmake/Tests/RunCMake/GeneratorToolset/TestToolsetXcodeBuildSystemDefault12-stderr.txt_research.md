# Research: sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetXcodeBuildSystemDefault12-stderr.txt

## Purpose
This stderr baseline file is a golden-output fixture for the RunCMake test named `TestToolsetXcodeBuildSystemDefault12`. It captures the expected observable outcome that the harness compares against after configure, build, install, or test execution.

## Important APIs/Data Structures
- Primary data structure: raw line-oriented text interpreted by the RunCMake harness as expected stderr baseline.
- Content signal: the opening lines encode the key expectation, starting with `^CMake Error at TestToolsetXcodeBuildSystemDefault12\.cmake:[0-9]+ \(message\):
  CMAKE_GENERATOR_TOOLSET is "Test Toolset" as expected\.
Ca`.
- The text embeds diagnostic phrasing that doubles as an assertion on parser wording and policy behavior.

## Control Flow
- There is no executable control flow inside the fixture itself; the harness reads it after running the companion `.cmake` test case.
- A matching `run_cmake(...)` or `run_cmake_command(...)` invocation selects this file by stem and channel (`stderr`, `stdout`, or `result`).

## Dependencies
- Consumed by the local RunCMake harness in the same directory as `TestToolsetXcodeBuildSystemDefault12-stderr.txt`.
- Closest source-side companions: `sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetXcodeBuildSystemDefault12.cmake`.

## Integration Points
- Integrates with CMake’s regression suite as a stable reference output.
- Binds the behavior of the named test to exact messages or status codes, so implementation changes that alter wording can fail the test even if semantics stay similar.

## Risks
- These fixtures are brittle by design: small diagnostic wording changes or platform-specific formatting differences can cause false regressions.
- Sparse fixtures can underspecify behavior if they only assert success or failure without enough textual context.

## Test/Build Signals
- Test signal: this file is only meaningful when the `TestToolsetXcodeBuildSystemDefault12` test is invoked from the directory’s `RunCMakeTest.cmake` harness or equivalent caller.
- A non-empty stderr fixture implies the scenario is expected to fail or warn, and the wording is part of the contract.
