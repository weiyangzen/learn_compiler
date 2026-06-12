# Research: sources/cmake/Tests/RunCMake/find_package/UnwindIncludeInvalidFindPackage-result.txt

## Purpose
Expected process-result oracle for `UnwindIncludeInvalidFindPackage`. It distinguishes success from failure for scenarios that intentionally trigger parser or policy errors.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `1`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `UnwindIncludeInvalidFindPackage-stderr.txt`, `UnwindIncludeInvalidFindPackage.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `UnwindIncludeInvalidFindPackage` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `UnwindIncludeInvalidFindPackage-stderr.txt`, `UnwindIncludeInvalidFindPackage.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
a coarse result file can miss partial regressions when the exit status stays the same but diagnostics change; unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `UnwindIncludeInvalidFindPackage` directly in the `find_package` suite. Failure propagation is intentional and part of the expected outcome.
