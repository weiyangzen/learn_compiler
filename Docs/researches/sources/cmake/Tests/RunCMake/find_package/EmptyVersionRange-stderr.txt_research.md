# Research: sources/cmake/Tests/RunCMake/find_package/EmptyVersionRange-stderr.txt

## Purpose
Expected stderr oracle for `EmptyVersionRange`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Error at EmptyVersionRange\.cmake:[0-9]+ \(find_package\):`; `  find_package specified version range is empty\.`; `Call Stack \(most recent call first\):`; `  CMakeLists\.txt:[0-9]+ \(include\)`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `EmptyVersionRange-result.txt`, `EmptyVersionRange.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `EmptyVersionRange` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `EmptyVersionRange-result.txt`, `EmptyVersionRange.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; version-range parsing is vulnerable to off-by-one endpoint handling and normalization differences such as leading zeros or inclusive/exclusive bounds.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `EmptyVersionRange` directly in the `find_package` suite.
