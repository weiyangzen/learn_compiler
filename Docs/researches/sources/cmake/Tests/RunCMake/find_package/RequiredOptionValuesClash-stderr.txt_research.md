# Research: sources/cmake/Tests/RunCMake/find_package/RequiredOptionValuesClash-stderr.txt

## Purpose
Expected stderr oracle for `RequiredOptionValuesClash`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Error at RequiredOptionValuesClash\.cmake:4 \(find_package\):`; `  find_package for module Foo was made REQUIRED with`; `  CMAKE_REQUIRE_FIND_PACKAGE_Foo but CMAKE_DISABLE_FIND_PACKAGE_Foo is`; `  enabled\.  A REQUIRED package cannot be disabled\.`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `RequiredOptionValuesClash-result.txt`, `RequiredOptionValuesClash.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `RequiredOptionValuesClash` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `RequiredOptionValuesClash-result.txt`, `RequiredOptionValuesClash.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `RequiredOptionValuesClash` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
