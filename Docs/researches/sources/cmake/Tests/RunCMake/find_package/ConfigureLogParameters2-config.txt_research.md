# Research: sources/cmake/Tests/RunCMake/find_package/ConfigureLogParameters2-config.txt

## Purpose
Expected configure-log oracle for `ConfigureLogParameters2`. It captures structured `find_package` event data, including requested versions, settings, candidates, and final resolution, so the test can validate CMake's configure-log schema.

## Important APIs/Data Structures
The file is YAML-like oracle data. Important structures are `events`, `kind`, `find_package-v1`, `version_request`, `settings`, `candidates`, `found`, `search_context`, which together describe the logged `find_package` transaction.

## Control Flow
There is no executable control flow in this file. RunCMake loads it after the scenario finishes and compares the produced stream or configure-log output against this oracle.

## Dependencies
Key dependencies are CMake configure-log support and the local `ConfigureLog` helper tree referenced by path variables; nearby fixture files `ConfigureLogParameters2-stderr.txt`, `ConfigureLogParameters2.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `ConfigureLogParameters2` scenario; the RunCMake comparison step consumes this file after the paired scenario finishes; the closest same-family or same-directory fixtures are `ConfigureLogParameters2-stderr.txt`, `ConfigureLogParameters2.cmake`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`.

## Risks
## Risks
configure-log schema or ordering changes can invalidate the oracle even when lookup behavior is still acceptable.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `ConfigureLogParameters2` directly in the `find_package` suite. Configure-log output is part of the assertion surface.
