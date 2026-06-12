# Research: sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetXcodeBuildSystemDefault12.cmake

## Purpose
This scenario script defines the `TestToolsetXcodeBuildSystemDefault12` RunCMake test case. It configures a narrow generator-expression, policy, install, compiler, or platform condition so the harness can validate a single behavior with controlled inputs.

## Important APIs/Data Structures
- Key CMake commands used: `message()`, `if()`, `else()`, `endif()`.

## Control Flow
- The script configures a minimal project state and encodes the scenario-specific action or property query that should succeed, warn, or fail.
- Any explicit `message()` calls are part of the observable contract and can feed stdout/stderr reference files.

## Dependencies
- Depends on the shared `RunCMake` module and the directory-local fixture naming convention used by the regression harness.
- Tight file-level companions: `sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetXcodeBuildSystemDefault12-stderr.txt`, `sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetXcodeBuildSystemDefault12-stdout.txt`, `sources/cmake/Tests/RunCMake/GeneratorToolset/TestToolsetXcodeBuildSystemDefault12-result.txt`.

## Integration Points
- Integrates with a same-stem stdout/stderr/result fixture or check script, and is normally selected by name from the directory’s `RunCMakeTest.cmake` file.

## Risks
- These test-case scripts are intentionally narrow; a small change in target names, policy defaults, or diagnostic wording can flip the expected outcome.

## Test/Build Signals
- Test signal: the scenario’s stem ties it to same-name `-stderr.txt`, `-stdout.txt`, `-result.txt`, or `-check.cmake` files when those exist.
