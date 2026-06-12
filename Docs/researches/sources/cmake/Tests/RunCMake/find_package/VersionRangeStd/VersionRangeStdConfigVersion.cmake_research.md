# Research: sources/cmake/Tests/RunCMake/find_package/VersionRangeStd/VersionRangeStdConfigVersion.cmake

## Purpose
- This file implements a package version gate for `find_package(... CONFIG)`. It decides whether the discovered package version is compatible, exact, or unsuitable for the caller request.
- Within the test suite it acts as the semantic core of version-range validation, because `find_package()` passes version request metadata into this script and consumes the compatibility variables it sets.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `if()`, `message()`, `endif()`.
- Important package-version variables include `PACKAGE_FIND_VERSION*`, `PACKAGE_VERSION`, `PACKAGE_VERSION_COMPATIBLE`, and `PACKAGE_VERSION_UNSUITABLE`.
- Notable variables or symbolic tokens present in the file: `NOT`, `PACKAGE_FIND_VERSION`, `VERSION_EQUAL`, `SEND_ERROR`, `PACKAGE_FIND_VERSION_MAJOR`.

## Control Flow
- Control flow is driven by `if()` branches.
- The script computes compatibility flags from the requested version variables and then exits, letting `find_package()` interpret the resulting booleans.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/find_package` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/find_package/VersionRangeStd/VersionRangeStdConfig.cmake`.
- It is loaded indirectly by `find_package()` resolution, so its dependencies are the calling test script, `CMAKE_PREFIX_PATH`/search roots, and the package name requested.

## Integration Points
- The main integration point is the `RunCMake/find_package` harness, which executes or references this file as part of an isolated regression scenario.
- It integrates with CMake's config-package loader rather than with a standalone project target. The caller reaches it only through `find_package()` discovery.

## Risks
- Package-config tests are sensitive to version parsing rules and to subtle behavior differences between exact-match, lower-bound, upper-bound, and range syntax.

## Test/Build Signals
- This artifact contributes to `RunCMake/find_package` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include SEND_ERROR: Wrong value for PACKAGE_FIND_VERSION: ${PACKAGE_FIND_VERSION}; SEND_ERROR: Wrong value for PACKAGE_FIND_VERSION_MAJOR: ${PACKAGE_FIND_VERSION_MAJOR}; SEND_ERROR: Wrong value for PACKAGE_FIND_VERSION_MINOR: ${PACKAGE_FIND_VERSION_MINOR}, showing that the script encodes its own pass/fail conditions.
- Command usage such as `if()`, `message()`, `endif()` indicates whether the file contributes at configure time, script time, or post-build verification time.
