# Research: sources/cmake/Tests/RunCMake/target_sources/ConfigNotAllowed-stderr.txt

## Purpose
Stderr regex oracle for the `ConfigNotAllowed` RunCMake scenario in `target_sources`. It defines what the harness should treat as the expected non-source output.

## Important APIs/Data Structures
There are no executable APIs here; the important structure is the fixture text itself, typically a regex or exact-token expectation consumed by the RunCMake comparison helpers. Representative tokens: `CMake`, `Error`, `CMakeLists`, `.txt:`.

## Control Flow
The file participates after configure/build execution. RunCMake loads it as the expected output for the sibling scenario and compares the real result stream or status code against this fixture. Content preview: CMake Error in CMakeLists\.txt: Target "somelib" has source files which vary by configuration\. This is not supported by the "[^"]+" generator\. Config "Debug": .*/Tests/RunCMake/target_sources/empty_1\.cpp .*/Tests/R...

## Dependencies
Depends on the scenario file with the same basename prefix and on RunCMake’s comparison logic that interprets these fixtures as exact strings or regular expressions.

## Integration Points
This fixture is part of the scenario contract: removing or drifting it breaks the expectation side of the test even if the scenario script still runs.

## Risks
Fixtures are intentionally brittle. Diagnostic wording, path formatting, or generator-specific output changes can cause failures even when the underlying behavior is arguably still correct.

## Test/Build Signals
Direct regression oracle: this file is the thing compared against observed stdout/stderr/result state.
