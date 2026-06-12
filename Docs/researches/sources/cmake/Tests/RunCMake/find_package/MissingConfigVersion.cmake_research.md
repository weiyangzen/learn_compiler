# Research: sources/cmake/Tests/RunCMake/find_package/MissingConfigVersion.cmake

## Purpose
Config-version hook for a config-mode package. It inspects the caller's requested version or range, sets `PACKAGE_VERSION` compatibility outputs, and in some cases deliberately stresses policy-stack behavior.

## Important APIs/Data Structures
Important APIs and data carriers are commands `find_package`; package calls `find_package(NotHere)`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `NotHere`.

## Dependencies
Key dependencies are built-in CMake commands such as `find_package`; nearby fixture files `MissingConfigVersion-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`, `ConfigureLogParameters2-config.txt`.

## Integration Points
## Integration points
`RunCMakeTest.cmake` schedules the `MissingConfigVersion` scenario; the closest same-family or same-directory fixtures are `MissingConfigVersion-stdout.txt`, `ConfigureLogParameters1-config.txt`, `ConfigureLogParameters1-stderr.txt`, `ConfigureLogParameters1.cmake`; its lookup surface touches packages `NotHere`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
`RunCMakeTest.cmake` invokes `MissingConfigVersion` directly in the `find_package` suite.
