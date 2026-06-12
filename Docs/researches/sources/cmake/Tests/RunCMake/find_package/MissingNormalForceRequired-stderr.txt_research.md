# Research: sources/cmake/Tests/RunCMake/find_package/MissingNormalForceRequired-stderr.txt

## Purpose
Expected stderr oracle for `MissingNormalForceRequired`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Error at MissingNormalForceRequired\.cmake:2 \(find_package\):`; `  No "FindNotHere\.cmake" found in CMAKE_MODULE_PATH\.`; `  This package is considered required because the`; `  CMAKE_REQUIRE_FIND_PACKAGE_NotHere variable has been enabled\.`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `MissingNormalForceRequired-result.txt`, `MissingNormalForceRequired.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `MissingNormalForceRequired` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `MissingNormalForceRequired-result.txt`, `MissingNormalForceRequired.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `MissingNormalForceRequired` directly in the `find_package` suite.
