# Research: sources/cmake/Tests/RunCMake/GenEx-TARGET_FILE/RunCMakeTest.cmake

## Purpose
- Acts as the RunCMake harness entrypoint for this test directory, enumerating named `run_cmake(...)` cases and therefore defining the scenario matrix exercised by CMake's test driver.

## Important APIs/Data Structures
- Primary CMake commands: `include()`.
- Additional commands/macros observed: `run_cmake()`, `if()`, `endif()`, `run_cmake_with_options()`, `else()`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.
- The harness dispatches each named case to the shared `RunCMake` infrastructure, which configures the matching `<case>.cmake` file and compares emitted output against sibling expectation files.

## Dependencies
- Depends on the shared `RunCMake` test module provided by the CMake test suite.

## Integration Points
- Integrates with the `GenEx-TARGET_FILE` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.

## Risks
- Primary risk is brittle coupling to exact test harness behavior and to platform/generator-specific semantics exercised by the fixture.

## Test/Build Signals
- Build/test signal comes from executing named cases: `TARGET_FILE-recursion`, `OUTPUT_NAME-recursion`, `TARGET_BUNDLE_DIR_NAME`, `TARGET_FILE_DIR-dependency`, `TARGET_FILE_DIR-no-dependency`, `TARGET_FILE_PREFIX-imported-target`, `TARGET_FILE_PREFIX`, `TARGET_FILE_PREFIX-non-valid-target`, `TARGET_LINKER_FILE_PREFIX-non-valid-target`, `TARGET_FILE_SUFFIX`, `TARGET_FILE_SUFFIX-imported-target`, `TARGET_FILE_SUFFIX-non-valid-target`, ....
