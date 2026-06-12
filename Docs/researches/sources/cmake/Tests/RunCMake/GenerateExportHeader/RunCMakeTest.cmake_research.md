# Research: sources/cmake/Tests/RunCMake/GenerateExportHeader/RunCMakeTest.cmake

## Purpose
- Acts as the RunCMake harness entrypoint for this test directory, enumerating named `run_cmake(...)` cases and therefore defining the scenario matrix exercised by CMake's test driver.

## Important APIs/Data Structures
- Primary CMake commands: `include()`, `function()`, `set()`, `file()`, `string()`.
- Additional commands/macros observed: `if()`, `endif()`, `run_cmake()`, `run_cmake_command()`, `foreach()`, `endforeach()`, `endfunction()`, `run_GEH()`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.
- The harness dispatches each named case to the shared `RunCMake` infrastructure, which configures the matching `<case>.cmake` file and compares emitted output against sibling expectation files.

## Dependencies
- Depends on the shared `RunCMake` test module provided by the CMake test suite.

## Integration Points
- Integrates with the `GenerateExportHeader` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.

## Risks
- Primary risk is brittle coupling to exact test harness behavior and to platform/generator-specific semantics exercised by the fixture.

## Test/Build Signals
- Build/test signal comes from executing named cases: `GEH`.
