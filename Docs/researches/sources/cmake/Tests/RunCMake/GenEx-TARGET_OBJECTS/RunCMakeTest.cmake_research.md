# Research: sources/cmake/Tests/RunCMake/GenEx-TARGET_OBJECTS/RunCMakeTest.cmake

## Purpose
- Acts as the RunCMake harness entrypoint for this test directory, enumerating named `run_cmake(...)` cases and therefore defining the scenario matrix exercised by CMake's test driver.

## Important APIs/Data Structures
- Primary CMake commands: `include()`, `function()`, `set()`.
- Additional commands/macros observed: `run_cmake_with_options()`, `run_cmake_command()`, `endfunction()`, `run_cmake_and_build()`, `run_cmake()`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.
- The harness dispatches each named case to the shared `RunCMake` infrastructure, which configures the matching `<case>.cmake` file and compares emitted output against sibling expectation files.

## Dependencies
- Depends on the shared `RunCMake` test module provided by the CMake test suite.

## Integration Points
- Integrates with the `GenEx-TARGET_OBJECTS` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.

## Risks
- Primary risk is brittle coupling to exact test harness behavior and to platform/generator-specific semantics exercised by the fixture.

## Test/Build Signals
- Build/test signal comes from executing named cases: `SOURCE_FILES-noexist`, `SOURCE_FILES-not-in-target`, `SOURCE_FILES-imported`, `SOURCE_FILES-relative`, `invalid`.
