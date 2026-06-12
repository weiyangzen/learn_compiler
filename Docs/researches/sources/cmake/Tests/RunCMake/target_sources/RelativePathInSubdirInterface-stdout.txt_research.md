# Research: sources/cmake/Tests/RunCMake/target_sources/RelativePathInSubdirInterface-stdout.txt

## Purpose
Stdout regex oracle for the `RelativePathInSubdirInterface` RunCMake scenario in `target_sources`. It defines what the harness should treat as the expected non-source output.

## Important APIs/Data Structures
There are no executable APIs here; the important structure is the fixture text itself, typically a regex or exact-token expectation consumed by the RunCMake comparison helpers. Representative tokens: `iface:`, `Tests/RunCMake/target_sources/RelativePathInSubdirInterface/subdir_empty_1`, `.cpp`, `Tests/RunCMake/target_sources/RelativePathInSubdirInterface/subdir_empty_2`.

## Control Flow
The file participates after configure/build execution. RunCMake loads it as the expected output for the sibling scenario and compares the real result stream or status code against this fixture. Content preview: -- iface: .*Tests/RunCMake/target_sources/RelativePathInSubdirInterface/subdir_empty_1\.cpp;.*Tests/RunCMake/target_sources/RelativePathInSubdirInterface/subdir_empty_2\.cpp;.*Tests/RunCMake/target_sources/RelativePat...

## Dependencies
Depends on the scenario file with the same basename prefix and on RunCMake’s comparison logic that interprets these fixtures as exact strings or regular expressions.

## Integration Points
This fixture is part of the scenario contract: removing or drifting it breaks the expectation side of the test even if the scenario script still runs.

## Risks
Fixtures are intentionally brittle. Diagnostic wording, path formatting, or generator-specific output changes can cause failures even when the underlying behavior is arguably still correct.

## Test/Build Signals
Direct regression oracle: this file is the thing compared against observed stdout/stderr/result state.
