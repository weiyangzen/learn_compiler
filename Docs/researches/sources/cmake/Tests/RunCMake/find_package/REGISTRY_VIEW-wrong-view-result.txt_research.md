# Research: sources/cmake/Tests/RunCMake/find_package/REGISTRY_VIEW-wrong-view-result.txt

## Purpose
Expected process-result oracle for `REGISTRY_VIEW-wrong-view`. It distinguishes success from failure for scenarios that intentionally trigger parser or policy errors.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `1`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are Windows registry-view semantics when the host platform enables those tests; nearby fixture files `REGISTRY_VIEW-wrong-view-stderr.txt`, `REGISTRY_VIEW-wrong-view.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `REGISTRY_VIEW-wrong-view` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `REGISTRY_VIEW-wrong-view-stderr.txt`, `REGISTRY_VIEW-wrong-view.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
a coarse result file can miss partial regressions when the exit status stays the same but diagnostics change; Windows-only behavior can diverge by architecture, host view, or missing registry tooling.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `REGISTRY_VIEW-wrong-view` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
