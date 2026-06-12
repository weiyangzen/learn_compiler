# Research: sources/cmake/Tests/RunCMake/GenEx-LIST/RunCMakeTest.cmake

## Purpose
- Acts as the RunCMake harness entrypoint for this test directory, enumerating named `run_cmake(...)` cases and therefore defining the scenario matrix exercised by CMake's test driver.

## Important APIs/Data Structures
- Primary CMake commands: `include()`, `function()`, `set()`.
- Additional commands/macros observed: `run_cmake()`, `run_cmake_with_options()`, `endfunction()`, `foreach()`, `check_list_syntax()`, `endforeach()`, `unset()`, `run_cmake_command()`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.
- The harness dispatches each named case to the shared `RunCMake` infrastructure, which configures the matching `<case>.cmake` file and compares emitted output against sibling expectation files.

## Dependencies
- Depends on the shared `RunCMake` test module provided by the CMake test suite.

## Integration Points
- Integrates with the `GenEx-LIST` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.

## Risks
- Primary risk is brittle coupling to exact test harness behavior and to platform/generator-specific semantics exercised by the fixture.

## Test/Build Signals
- Build/test signal comes from executing named cases: `no-arguments`, `bad-option`, `GET-wrong-index1`, `GET-wrong-index2`, `GET-wrong-index3`, `SUBLIST-wrong-argument1`, `SUBLIST-wrong-argument2`, `INSERT-wrong-index1`, `INSERT-wrong-index2`, `REMOVE_AT-wrong-index1`, `REMOVE_AT-wrong-index2`, `REMOVE_AT-wrong-index3`, ....
