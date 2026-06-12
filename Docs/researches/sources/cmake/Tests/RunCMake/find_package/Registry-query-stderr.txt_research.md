# Research: sources/cmake/Tests/RunCMake/find_package/Registry-query-stderr.txt

## Purpose
Expected stderr oracle for `Registry-query`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `^CMake Warning \(deprecated\) at Registry-query\.cmake:[0-9]+ \(cmake_`; `  The OLD behavior for policy CMP0134 will be removed from a future ve`; `  of CMake\.`; `  The cmake-policies\(7\) manual explains that the OLD behaviors of al`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are Windows registry-view semantics when the host platform enables those tests; nearby fixture files `Registry-query.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `Registry-query` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `Registry-query.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; Windows-only behavior can diverge by architecture, host view, or missing registry tooling.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `Registry-query` directly in the `find_package` suite.
