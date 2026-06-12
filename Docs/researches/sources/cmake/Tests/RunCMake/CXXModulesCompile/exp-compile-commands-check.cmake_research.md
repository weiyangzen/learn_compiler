# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/exp-compile-commands-check.cmake

## Purpose
File facts: extension `.cmake`, 25 lines, 714 characters, located under `sources/cmake/Tests/RunCMake/CXXModulesCompile`.
- Acts as a post-run assertion script that validates generated output against expected conditions for this case.

## Important APIs/Data Structures
- Core CMake commands observed: if, list, endif, file, string, math, foreach, endforeach.
- Important variables flowing through the file: RunCMake_TEST_BINARY_DIR, compile_commands, length, item, entry, output.

## Control Flow
- The script uses `foreach` expansion to stamp out multiple near-identical cases, so behavior scales from one template rather than hand-authored repetitions.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- The main risk is silent expectation drift if sibling fixtures evolve without corresponding updates to this scenario script.

## Test/Build Signals
- Failure is usually surfaced by appending to `RunCMake_TEST_FAILED`, making this file part of the assertion layer rather than the scenario setup layer.
