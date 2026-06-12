# Research: sources/cmake/Tests/RunCMake/find_package/MissingConfig-stderr.txt

## Purpose
Expected stderr oracle for `MissingConfig`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Warning at MissingConfig\.cmake:2 \(message\):`; `  This warning must be reachable\.`; `Call Stack \(most recent call first\):`; `  CMakeLists\.txt:3 \(include\)$`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `MissingConfig-stdout.txt`, `MissingConfig.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `MissingConfig` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `MissingConfig-stdout.txt`, `MissingConfig.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `MissingConfig` directly in the `find_package` suite.
