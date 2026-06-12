# Research: sources/cmake/Tests/RunCMake/find_package/UnwindIncludeInvalidFindPackage-stderr.txt

## Purpose
Expected stderr oracle for `UnwindIncludeInvalidFindPackage`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Warning at UnwindInclude/UnwindInvalidFindPackage\.cmake:1 \(fin`; `  By not providing "Findfoo\.cmake" in CMAKE_MODULE_PATH this project `; `  asked CMake to find a package configuration file provided by "foo", `; `  CMake did not find one\.`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `UnwindIncludeInvalidFindPackage-result.txt`, `UnwindIncludeInvalidFindPackage.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `UnwindIncludeInvalidFindPackage` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `UnwindIncludeInvalidFindPackage-result.txt`, `UnwindIncludeInvalidFindPackage.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `UnwindIncludeInvalidFindPackage` directly in the `find_package` suite.
