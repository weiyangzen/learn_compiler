# Research: sources/cmake/Tests/RunCMake/WriteCompilerDetectionHeader/FileTypo.cmake

## Purpose
Negative API-usage scenario for the deprecated `WriteCompilerDetectionHeader` module that uses a misspelled `FILE`-style argument path to check keyword validation.

## Important APIs/Data Structures
Generally includes `WriteCompilerDetectionHeader` and invokes `write_compiler_detection_header` with a deliberately invalid argument combination. Important data is the exact malformed keyword or value encoded in the scenario name.

## Control Flow
The file sets up the invalid invocation directly at configure time. The test passes only if CMake rejects the call with the expected result/stderr fixture.

## Dependencies
Depends on the legacy module and its argument-validation code paths.

## Integration Points
Launched by `RunCMakeTest.cmake`; expected diagnostics are captured in sibling `-stderr.txt` and `-result.txt` fixtures.

## Risks
These scenarios are intentionally brittle against diagnostic wording changes, because they verify user-facing validation behavior.

## Test/Build Signals
A passing run is usually a configure failure with a known error message, not a successful build.
