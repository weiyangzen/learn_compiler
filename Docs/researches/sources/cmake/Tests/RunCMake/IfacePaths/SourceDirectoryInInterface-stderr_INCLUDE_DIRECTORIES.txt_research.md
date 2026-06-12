# Research: sources/cmake/Tests/RunCMake/IfacePaths/SourceDirectoryInInterface-stderr_INCLUDE_DIRECTORIES.txt

## Purpose
This stderr baseline file is a golden-output fixture for the RunCMake test named `SourceDirectoryInInterface-stderr_INCLUDE_DIRECTORIES.txt`. It captures the expected observable outcome that the harness compares against after configure, build, install, or test execution.

## Important APIs/Data Structures
- Primary data structure: raw line-oriented text interpreted by the RunCMake harness as expected stderr baseline.
- Content signal: the opening lines encode the key expectation, starting with `CMake Error in CMakeLists\.txt:
  Target "testTarget" INTERFACE_INCLUDE_DIRECTORIES property contains path:

    ".*RunCMake/IfacePaths/foo"`.
- The text embeds diagnostic phrasing that doubles as an assertion on parser wording and policy behavior.

## Control Flow
- There is no executable control flow inside the fixture itself; the harness reads it after running the companion `.cmake` test case.
- A matching `run_cmake(...)` or `run_cmake_command(...)` invocation selects this file by stem and channel (`stderr`, `stdout`, or `result`).

## Dependencies
- Consumed by the local RunCMake harness in the same directory as `SourceDirectoryInInterface-stderr_INCLUDE_DIRECTORIES.txt`.
- Closest source-side companions: `sources/cmake/Tests/RunCMake/IfacePaths/SourceDirectoryInInterface-stderr_INCLUDE_DIRECTORIES.txt`.

## Integration Points
- Integrates with CMake’s regression suite as a stable reference output.
- Binds the behavior of the named test to exact messages or status codes, so implementation changes that alter wording can fail the test even if semantics stay similar.

## Risks
- These fixtures are brittle by design: small diagnostic wording changes or platform-specific formatting differences can cause false regressions.
- Sparse fixtures can underspecify behavior if they only assert success or failure without enough textual context.

## Test/Build Signals
- Test signal: this file is only meaningful when the `SourceDirectoryInInterface-stderr_INCLUDE_DIRECTORIES.txt` test is invoked from the directory’s `RunCMakeTest.cmake` harness or equivalent caller.
