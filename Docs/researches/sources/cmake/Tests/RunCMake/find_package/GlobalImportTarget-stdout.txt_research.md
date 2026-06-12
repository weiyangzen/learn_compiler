# Research: sources/cmake/Tests/RunCMake/find_package/GlobalImportTarget-stdout.txt

## Purpose
Expected stdout oracle for `GlobalImportTarget`. It records the user-visible status stream that proves the scenario followed the intended `find_package` branch or path selection.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `-- IMPORTED TARGET imported_local_target has GLOBAL scope: TRUE`; `-- IMPORTED TARGET imported_global_target has GLOBAL scope: TRUE`; `-- IMPORTED TARGET imported_local_ex has GLOBAL scope: TRUE`; `-- IMPORTED TARGET imported_global_ex has GLOBAL scope: TRUE`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `GlobalImportTarget.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `GlobalImportTarget` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `GlobalImportTarget.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `GlobalImportTarget` directly in the `find_package` suite. Human-readable status output is also used as a behavioral signal.
