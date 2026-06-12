# Research: sources/cmake/Tests/RunCMake/find_package/MissingConfigDebugPkg-stderr.txt

## Purpose
Expected stderr oracle for `MissingConfigDebugPkg`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `  <PackageName>_ROOT CMake variable.*`; `  CMAKE_PREFIX_PATH variable.*`; `  CMAKE_FRAMEWORK_PATH and CMAKE_APPBUNDLE_PATH variables.*`; `  Env variable NotHere_DIR.*`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `MissingConfigDebugPkg.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `MissingConfigDebugPkg` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `MissingConfigDebugPkg.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `MissingConfigDebugPkg` directly in the `find_package` suite.
