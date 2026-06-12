# Research: sources/cmake/Tests/RunCMake/find_package/FromPATHEnvDebugPkg-stdout.txt

## Purpose
Expected stdout oracle for `FromPATHEnvDebugPkg`. It records the user-visible status stream that proves the scenario followed the intended `find_package` branch or path selection.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `-- Resolved_FOUND='0'`; `-- Resolved_FOUND='0'`; `-- Resolved_FOUND='0'`; `-- Resolved_FOUND='0'`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `FromPATHEnvDebugPkg-stderr.txt`, `FromPATHEnvDebugPkg.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `FromPATHEnvDebugPkg` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `FromPATHEnvDebugPkg-stderr.txt`, `FromPATHEnvDebugPkg.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; path-resolution tests are sensitive to host path normalization, separator rules, symlink handling, and environment leakage.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `FromPATHEnvDebugPkg` directly in the `find_package` suite. Human-readable status output is also used as a behavioral signal.
