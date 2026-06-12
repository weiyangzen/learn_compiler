# Research: sources/cmake/Tests/RunCMake/find_package/RequiredVarOptional-stderr.txt

## Purpose
Expected stderr oracle for `RequiredVarOptional`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Error at RequiredVarOptional\.cmake:[0-9]+ \(find_package\):`; `  By not providing "FindDoesNotExist\.cmake" in CMAKE_MODULE_PATH this`; `  has asked CMake to find a package configuration file provided by`; `  "DoesNotExist", but CMake did not find one\.`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `RequiredVarOptional-result.txt`, `RequiredVarOptional.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `RequiredVarOptional` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `RequiredVarOptional-result.txt`, `RequiredVarOptional.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `RequiredVarOptional` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
