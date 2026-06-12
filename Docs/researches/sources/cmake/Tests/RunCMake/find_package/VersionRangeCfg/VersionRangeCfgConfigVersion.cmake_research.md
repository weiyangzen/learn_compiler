# Research: sources/cmake/Tests/RunCMake/find_package/VersionRangeCfg/VersionRangeCfgConfigVersion.cmake

## Purpose
Config-version hook for a config-mode package. It inspects the caller's requested version or range, sets `PACKAGE_VERSION` compatibility outputs, and in some cases deliberately stresses policy-stack behavior.

## Important APIs/Data Structures
Important APIs and data carriers are commands `if`, `message`, `endif`, `else`, `set`; variables `PACKAGE_FIND_VERSION_COMPLETE`, `PACKAGE_FIND_VERSION`, `VERSION_EQUAL`, `PACKAGE_FIND_VERSION_MAJOR`, `PACKAGE_FIND_VERSION_MINOR`, `PACKAGE_FIND_VERSION_PATCH`, `PACKAGE_FIND_VERSION_TWEAK`, `PACKAGE_FIND_VERSION_RANGE`.

## Control Flow
The script runs in straightforward CMake order and executes top-to-bottom as a small scenario script without additional abstraction layers.

## Dependencies
Key dependencies are built-in CMake commands such as `if`, `message`, `endif`, `else`, `set`; nearby fixture files `VersionRangeCfgConfig.cmake`.

## Integration Points
## Integration points
the closest same-family or same-directory fixtures are `VersionRangeCfgConfig.cmake`.

## Risks
## Risks
version-range parsing is vulnerable to off-by-one endpoint handling and normalization differences such as leading zeros or inclusive/exclusive bounds.

## Test/Build Signals
Its signal comes from transitive execution inside the local RunCMake `find_package` test subset.
