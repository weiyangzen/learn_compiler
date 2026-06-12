# Research: sources/cmake/Tests/RunCMake/Graphviz/no_interface_libs-check.cmake

## Purpose
This check script validates post-configure or post-build state for the `no_interface_libs` scenario. It acts as a second-stage assertion layer when raw stdout/stderr matching is not enough, typically by reading generated files, target metadata, or install artifacts.

## Important APIs/Data Structures
- Key CMake commands used: `include()`, `ensure_files_match()`.
- Important variables/data carriers: `RunCMake_TEST_BINARY_DIR`.

## Control Flow
- The script runs after the primary scenario has produced files or target state, then inspects those artifacts and appends failures into the RunCMake result channel when expectations are not met.
- It may import generated state from the build tree before evaluating assertions, which makes the script sensitive to prior configure/build side effects.

## Dependencies
- Depends on the shared `RunCMake` module and the directory-local fixture naming convention used by the regression harness.

## Integration Points
- Bridges raw execution and semantic validation by converting generated artifacts into pass/fail assertions for the harness.

## Risks
- Checks that read generated files can become brittle if file layout or serialization changes while semantics remain correct.
- Missing build-side setup in the primary scenario can produce misleading failures here because this script assumes artifacts already exist.

## Test/Build Signals
- Test signal: any mismatch is usually reported through `RunCMake_TEST_FAILED`, so failures represent semantic assertion breaks rather than configure crashes alone.
