# Research: sources/cmake/Tests/RunCMake/find_package/REGISTRY_VIEW-wrong-view-stderr.txt

## Purpose
Expected stderr oracle for `REGISTRY_VIEW-wrong-view`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Error at REGISTRY_VIEW-wrong-view\.cmake:[0-9]+ \(find_package\)`; `  find_package given invalid value for REGISTRY_VIEW: WRONG_VIEW`; `Call Stack \(most recent call first\):`; `  CMakeLists\.txt:[0-9]+ \(include\)`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are Windows registry-view semantics when the host platform enables those tests; nearby fixture files `REGISTRY_VIEW-wrong-view-result.txt`, `REGISTRY_VIEW-wrong-view.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `REGISTRY_VIEW-wrong-view` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `REGISTRY_VIEW-wrong-view-result.txt`, `REGISTRY_VIEW-wrong-view.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; Windows-only behavior can diverge by architecture, host view, or missing registry tooling.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `REGISTRY_VIEW-wrong-view` directly in the `find_package` suite.
