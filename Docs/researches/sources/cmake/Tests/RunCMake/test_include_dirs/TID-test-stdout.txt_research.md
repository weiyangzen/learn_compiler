# Research: sources/cmake/Tests/RunCMake/test_include_dirs/TID-test-stdout.txt

## Purpose
Stdout regex oracle for the `TID` RunCMake scenario in `test_include_dirs`. It defines what the harness should treat as the expected non-source output.

## Important APIs/Data Structures
There are no executable APIs here; the important structure is the fixture text itself, typically a regex or exact-token expectation consumed by the RunCMake comparison helpers. Representative tokens: `Test`, `project`, `Start`, `house`.

## Control Flow
The file participates after configure/build execution. RunCMake loads it as the expected output for the sibling scenario and compares the real result stream or status code against this fixture. Content preview: Test project .* Start 1: house\.dog 1/6 Test #1: house\.dog .+ +Passed +[0-9\.]+ sec Start 2: house\.cat 2/6 Test #2: house\.cat .+ +Passed +[0-9\.]+ sec Start 3: farm\.cow 3/6 Test #3: farm\.cow .+ +Passed +[0-9\.]+ ...

## Dependencies
Depends on the scenario file with the same basename prefix and on RunCMake’s comparison logic that interprets these fixtures as exact strings or regular expressions.

## Integration Points
This fixture is part of the scenario contract: removing or drifting it breaks the expectation side of the test even if the scenario script still runs.

## Risks
Fixtures are intentionally brittle. Diagnostic wording, path formatting, or generator-specific output changes can cause failures even when the underlying behavior is arguably still correct.

## Test/Build Signals
Direct regression oracle: this file is the thing compared against observed stdout/stderr/result state.
