# Research: sources/cmake/Tests/RunCMake/FindBoost/CMakePackage_MissingTarget/BoostConfigVersion.cmake

## Purpose
This mock `BoostConfig`-side input models a specific config-mode edge case for `FindBoost`, such as lowercase target prefixes, missing targets, newer package layouts, or absent header targets.

## Important APIs/Data Structures
Important CMake commands: `if`.

## Control Flow
The script is procedural CMake: it sets variables, then performs conditional branching.

## Dependencies
The file depends on `standard CMake built-in commands and variables`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindBoost` module-mode and config-mode tests; the generic `RunCMake` test driver; peer fixtures such as `MissingTarget-stdout.txt`, `MissingTarget.cmake`.

## Risks
Key risks: version and policy assertions can become stale when upstream CMake behavior changes.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
