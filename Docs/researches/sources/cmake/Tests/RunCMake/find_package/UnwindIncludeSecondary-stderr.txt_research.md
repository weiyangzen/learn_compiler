# Research: sources/cmake/Tests/RunCMake/find_package/UnwindIncludeSecondary-stderr.txt

## Purpose
Expected stderr oracle for `UnwindIncludeSecondary`. The file constrains warnings, fatal diagnostics, or debug-find traces that should appear when the paired scenario runs.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `CMake Warning at UnwindInclude/UnwindSecondary\.cmake:1 \(find_package`; `  Found package configuration file:`; `    [^`; `]*/Tests/RunCMake/find_package/UnwindInclude/SecondaryUnwindConfig\.cm`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are the experimental `UNWIND_INCLUDE` execution path and sibling unwind helper scripts; nearby fixture files `UnwindIncludeSecondary.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `UnwindIncludeSecondary` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `UnwindIncludeSecondary.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms; unwind semantics are context-sensitive, so errors can arise from include depth or unsupported command contexts rather than the target package itself.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `UnwindIncludeSecondary` directly in the `find_package` suite.
