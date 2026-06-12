# Research: sources/cmake/Tests/RunCMake/GenEx-GENEX_EVAL/GENEX_EVAL.cmake

## Purpose
This CMake script is a test input or helper that drives one focused build-system behavior. It primarily exists to configure variables, call CMake commands in a deterministic order, and expose the resulting state to the RunCMake harness.

## Important APIs/Data Structures
Targets or imported targets mentioned: `example`. Important CMake commands: `cmake_policy`, `enable_language`, `add_library`, `set_property`, `file`.

## Control Flow
The script is procedural CMake: it sets variables, then performs target or test creation.

## Dependencies
The file depends on `same-directory RunCMakeTest.cmake harness`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with generator-expression validation through RunCMake; the generic `RunCMake` test driver; peer fixtures such as `GENEX_EVAL-check.cmake`, `GENEX_EVAL-recursion1-stderr.txt`, `GENEX_EVAL-recursion1.cmake`, `GENEX_EVAL-recursion2-stderr.txt`.

## Risks
Key risks: version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
