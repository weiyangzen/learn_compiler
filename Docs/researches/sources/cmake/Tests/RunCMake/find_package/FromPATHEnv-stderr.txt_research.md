# Research: sources/cmake/Tests/RunCMake/find_package/FromPATHEnv-stderr.txt

## Purpose
Expected stderr oracle for `FromPATHEnv`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `^CMake Debug Log at FromPATHEnv\.cmake:[0-9]+ \(find_package\):`; `  find_package considered the following paths for FindResolved\.cmake:`; `    [^`; `]*/Modules/FindResolved\.cmake`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `FromPATHEnv-stdout.txt`, `FromPATHEnv.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `FromPATHEnv` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `FromPATHEnv-stdout.txt`, `FromPATHEnv.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `FromPATHEnv` directly in the `find_package` suite.
