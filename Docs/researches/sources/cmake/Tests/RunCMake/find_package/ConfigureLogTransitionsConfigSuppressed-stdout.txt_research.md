# Research: sources/cmake/Tests/RunCMake/find_package/ConfigureLogTransitionsConfigSuppressed-stdout.txt

## Purpose
Expected stdout oracle for `ConfigureLogTransitionsConfigSuppressed`. It records the user-visible status stream that proves the scenario followed the intended `find_package` branch or path selection.

## Important APIs/Data Structures
The important data structure is the ordered line stream or regex body consumed by RunCMake. Key lines include `-- NotDefined -> NotFound`; `-- Could NOT find ViaConfig \(missing: ViaConfig_DIR\)`; `-- NotFound -> NotFound`; `-- Could NOT find ViaConfig \(missing: ViaConfig_DIR\)`.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are CMake configure-log support and the local `ConfigureLog` helper tree referenced by path variables; nearby fixture files `ConfigureLogTransitionsConfigSuppressed-config.txt`, `ConfigureLogTransitionsConfigSuppressed.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `ConfigureLogTransitionsConfigSuppressed` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `ConfigureLogTransitionsConfigSuppressed-config.txt`, `ConfigureLogTransitionsConfigSuppressed.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
message wording, path normalization, or debug-find ordering changes can make the oracle brittle across CMake revisions and platforms.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `ConfigureLogTransitionsConfigSuppressed` directly in the `find_package` suite. Human-readable status output is also used as a behavioral signal.
