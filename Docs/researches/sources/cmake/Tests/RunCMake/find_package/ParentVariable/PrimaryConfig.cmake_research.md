# Research: sources/cmake/Tests/RunCMake/find_package/ParentVariable/PrimaryConfig.cmake

## Purpose
Config-mode package entry point used by the local `find_package` tests. It exposes or mutates package variables, may delegate to nested packages, and provides the observable behavior the driver script asserts.

## Important APIs/Data Structures
Important APIs and data carriers are commands `message`, `find_package`; package calls `find_package(Secondary)`.

## Control Flow
The script runs in straightforward CMake order and issues package lookups in this order: `Secondary`.

## Dependencies
Key dependencies are built-in CMake commands such as `message`, `find_package`; nearby fixture files `SecondaryConfig.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `SecondaryConfig.cmake`; its lookup surface touches packages `Secondary`.

## Risks
## Risks
the file is a narrow fixture, so its main risk is silent drift between the intended edge case and the behavior actually asserted by the surrounding test.

## Test/Build Signals
Its signal comes from transitive execution inside the local RunCMake `find_package` test subset. Failure propagation is intentional and part of the expected outcome. Human-readable status output is also used as a behavioral signal.
