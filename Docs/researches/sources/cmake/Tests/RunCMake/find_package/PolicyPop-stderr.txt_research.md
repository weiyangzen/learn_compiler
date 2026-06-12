# Research: sources/cmake/Tests/RunCMake/find_package/PolicyPop-stderr.txt

## Purpose
Expected stderr oracle for `PolicyPop`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `^CMake Error at PolicyPop/PolicyPopConfigVersion\.cmake:3 \(cmake_poli`; `  cmake_policy POP without matching PUSH`; `Call Stack \(most recent call first\):`; `  PolicyPop\.cmake:1 \(find_package\)`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are nearby fixture files `PolicyPop-result.txt`, `PolicyPop.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `PolicyPop` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `PolicyPop-result.txt`, `PolicyPop.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; policy-stack behavior is global enough that small engine changes can surface as hard-to-debug failures.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `PolicyPop` directly in the `find_package` suite.
