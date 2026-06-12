# Research: sources/cmake/Tests/RunCMake/find_package/EmptyVersionRange-result.txt

## Purpose
Expected process-result oracle for `EmptyVersionRange`. It distinguishes success from failure for scenarios that intentionally trigger parser or policy errors.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `1`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `EmptyVersionRange-stderr.txt`, `EmptyVersionRange.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `EmptyVersionRange` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `EmptyVersionRange-stderr.txt`, `EmptyVersionRange.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
a coarse result file can miss partial regressions when the exit status stays the same but diagnostics change; version-range parsing is vulnerable to off-by-one endpoint handling and normalization differences such as leading zeros or inclusive/exclusive bounds.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `EmptyVersionRange` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
