# Research: sources/cmake/Tests/RunCMake/FindBoost/CMakePackage_MissingTarget/BoostConfig.cmake

## Purpose
This mock `BoostConfig`-side input models a specific config-mode edge case for `FindBoost`, such as lowercase target prefixes, missing targets, newer package layouts, or absent header targets.

## Important APIs/Data Structures
Key variables: `Boost_INCLUDE_DIRS`, `Boost_DATE_TIME_FOUND`, `Boost_DATE_TIME_LIBRARY`, `Boost_LIBRARIES`.

## Control Flow
The script is procedural CMake: it sets variables, then performs a short sequence of configuration actions.

## Dependencies
The file depends on `standard CMake built-in commands and variables`. Relative-path sensitivity is important because many fixtures are located by name or by their installed-package layout rather than through a flexible search abstraction.

## Integration Points
This file integrates with `FindBoost` module-mode and config-mode tests; the generic `RunCMake` test driver; peer fixtures such as `BoostConfig.cmake`, `LegacyVars-LowercaseTargetPrefix.cmake`, `LegacyVars-NoHeaderTarget.cmake`, `LegacyVars-TargetsDefined.cmake`.

## Risks
Key risks: behavior is sensitive to cache, environment, or generator state.

## Test/Build Signals
Test and build signals: the surrounding harness provides the real pass/fail check.
