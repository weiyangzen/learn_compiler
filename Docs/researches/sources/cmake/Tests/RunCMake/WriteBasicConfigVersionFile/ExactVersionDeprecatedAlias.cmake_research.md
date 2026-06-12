# Research: sources/cmake/Tests/RunCMake/WriteBasicConfigVersionFile/ExactVersionDeprecatedAlias.cmake

## Purpose
Regression test for the deprecated exact-version compatibility alias in `write_basic_config_version_file()`. It validates that the alias continues to behave as expected while warning/deprecation policy remains in force.

## Important APIs/Data Structures
Uses the same generated-config pattern as the other module tests, centered on `write_basic_config_version_file` and configure-time flag inspection.

## Control Flow
Generates a config-version file using the deprecated alias path, then re-includes it with specific request versions to ensure the resolved compatibility behavior stays aligned with the documented exact-version semantics.

## Dependencies
Depends on the `WriteBasicConfigVersionFile` module and the exact alias behavior preserved for backward compatibility.

## Integration Points
Included by the family RunCMake driver as a targeted compatibility-regression scenario.

## Risks
Because it codifies deprecated behavior, it is intentionally sensitive to cleanup/refactor work in the helper module.

## Test/Build Signals
Success means the deprecated alias still maps to the expected exact-version behavior without unexpected compatibility outcomes.
