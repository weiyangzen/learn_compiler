# Research: sources/cmake/Tests/RunCMake/find_package/ConfigureLogParameters2-stderr.txt

## Purpose
Expected stderr oracle for `ConfigureLogParameters2`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `^CMake Debug Log at ConfigureLogParameters2\.cmake:[0-9]+ \(find_packa`; `  The internally managed CMAKE_FIND_PACKAGE_REDIRECTS_DIR\.`; `    [^`; `]*/Tests/RunCMake/find_package/ConfigureLogParameters2-build/CMakeFile`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are CMake configure-log support and the local `ConfigureLog` helper tree referenced by path variables; nearby fixture files `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `ConfigureLogParameters2` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `ConfigureLogParameters2-config.txt`, `ConfigureLogParameters2.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `ConfigureLogParameters2` directly in the `find_package` suite.
