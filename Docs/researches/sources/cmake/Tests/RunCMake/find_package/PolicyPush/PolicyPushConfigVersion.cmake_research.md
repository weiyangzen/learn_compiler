# Research: sources/cmake/Tests/RunCMake/find_package/PolicyPush/PolicyPushConfigVersion.cmake

## Purpose
Config-version hook for a config-mode package. It inspects the caller's requested version or range, sets `PACKAGE_VERSION` compatibility outputs, and in some cases deliberately stresses policy-stack behavior.

## Important APIs/Data Structures
Important APIs and data carriers are commands `set`, `cmake_policy`; variables `PACKAGE_VERSION`, `PACKAGE_VERSION_COMPATIBLE`.

## Control Flow
The script runs in straightforward CMake order and executes top-to-bottom as a small scenario script without additional abstraction layers.

## Dependencies
Key dependencies are built-in CMake commands such as `set`, `cmake_policy`; nearby fixture files `PolicyPushConfig.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `PolicyPushConfig.cmake`.

## Risks
## Risks
policy-stack behavior is global enough that small engine changes can surface as hard-to-debug failures.

## Test/Build Signals
Its signal comes from transitive execution inside the local RunCMake `find_package` test subset.
