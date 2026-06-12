# Research: sources/cmake/Tests/RunCMake/find_package/MissingNormalWarnNoModuleNew-stderr.txt

## Purpose
Expected stderr oracle for `MissingNormalWarnNoModuleNew`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Warning \(author\) at MissingNormalWarnNoModuleNew\.cmake:3 \(fi`; `  find_package called without either MODULE or CONFIG option and no`; `  FindNotHere\.cmake module is in CMAKE_MODULE_PATH\.  Add MODULE to`; `  exclusively request Module mode and fail if FindNotHere\.cmake is mi`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `MissingNormalWarnNoModuleNew.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `MissingNormalWarnNoModuleNew` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `MissingNormalWarnNoModuleNew.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `MissingNormalWarnNoModuleNew` directly in the `find_package` suite.
