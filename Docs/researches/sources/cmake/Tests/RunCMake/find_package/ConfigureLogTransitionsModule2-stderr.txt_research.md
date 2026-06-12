# Research: sources/cmake/Tests/RunCMake/find_package/ConfigureLogTransitionsModule2-stderr.txt

## Purpose
Expected stderr oracle for `ConfigureLogTransitionsModule2`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `^NotDefined -> NotFound`; `CMake Warning at ConfigureLogTransitionsModule2\.cmake:[0-9]+ \(find_p`; `  By not providing "FindViaModule\.cmake" in CMAKE_MODULE_PATH this pr`; `  has asked CMake to find a package configuration file provided by`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are CMake configure-log support and the local `ConfigureLog` helper tree referenced by path variables; nearby fixture files `ConfigureLogTransitionsModule2-config.txt`, `ConfigureLogTransitionsModule2.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `ConfigureLogTransitionsModule2` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `ConfigureLogTransitionsModule2-config.txt`, `ConfigureLogTransitionsModule2.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `ConfigureLogTransitionsModule2` directly in the `find_package` suite.
