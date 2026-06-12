# Research: sources/cmake/Tests/RunCMake/find_package/UnwindIncludeInvalidContext-stderr.txt

## Purpose
Expected stderr oracle for `UnwindIncludeInvalidContext`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Error at UnwindIncludeInvalidContext\.cmake:5 \(find_package\):`; `  find_package called with UNWIND_INCLUDE in an invalid context`; `Call Stack \(most recent call first\):`; `  CMakeLists\.txt:3 \(include\)`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `UnwindIncludeInvalidContext-result.txt`, `UnwindIncludeInvalidContext.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `UnwindIncludeInvalidContext` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `UnwindIncludeInvalidContext-result.txt`, `UnwindIncludeInvalidContext.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `UnwindIncludeInvalidContext` directly in the `find_package` suite.
