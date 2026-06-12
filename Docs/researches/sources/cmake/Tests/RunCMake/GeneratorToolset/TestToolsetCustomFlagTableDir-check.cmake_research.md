# Research: sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetCustomFlagTableDir-check.cmake

## Purpose
This check script validates post-configure or post-build state for the `TestToolsetCustomFlagTableDir` scenario. It acts as a second-stage assertion layer when raw stdout/stderr matching is not enough, typically by reading generated files, target metadata, or install artifacts.

## Important APIs/Data Structures
- Key CMake commands used: `set()`, `if()`, `string()`, `return()`, `endif()`, `file()`, `foreach()`, `endforeach()`.
- Important variables/data carriers: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_FAILED`.

## Control Flow
- The script runs after the primary scenario has produced files or target state, then inspects those artifacts and appends failures into the RunCMake result channel when expectations are not met.

## Dependencies
- Depends on the shared `RunCMake` module and the directory-local fixture naming convention used by the regression harness.
- Tight file-level companions: `sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetCustomFlagTableDir.cmake`.

## Integration Points
- Bridges raw execution and semantic validation by converting generated artifacts into pass/fail assertions for the harness.

## Risks
- Checks that read generated files can become brittle if file layout or serialization changes while semantics remain correct.
- Missing build-side setup in the primary scenario can produce misleading failures here because this script assumes artifacts already exist.

## Test/Build Signals
- Test signal: any mismatch is usually reported through `RunCMake_TEST_FAILED`, so failures represent semantic assertion breaks rather than configure crashes alone.
