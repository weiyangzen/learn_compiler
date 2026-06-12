# Research: sources/cmake/Tests/RunCMake/find_package/WrongVersionConfig.cmake

## Purpose
- This file is a synthetic package configuration script used by `find_package()` tests. It simulates the package-side response after config-mode discovery succeeds.
- Its purpose is to expose found-package variables or package metadata so the calling test can verify CMake's version-range, registry-view, or package-name behavior.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `set()`, `find_package()`.
- Important package-facing variables usually include `<Pkg>_FOUND`, `<Pkg>_VERSION`, and the package-name aliases that `find_package()` exports back to the caller.
- Notable variables or symbolic tokens present in the file: `CMAKE_PREFIX_PATH`, `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
- Control flow is driven by a `find_package()` call followed by result validation.
- After config-mode loading, the script sets package-visible state and may raise errors if incoming version metadata does not match the scenario's expectations.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/find_package` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/find_package/WrongVersion.cmake`, `sources/cmake/Tests/RunCMake/find_package/WrongVersionConfig-stderr.txt`.
- It is loaded indirectly by `find_package()` resolution, so its dependencies are the calling test script, `CMAKE_PREFIX_PATH`/search roots, and the package name requested.

## Integration Points
- The main integration point is the `RunCMake/find_package` harness, which executes or references this file as part of an isolated regression scenario.
- It integrates with CMake's config-package loader rather than with a standalone project target. The caller reaches it only through `find_package()` discovery.

## Risks
- Package-config tests are sensitive to version parsing rules and to subtle behavior differences between exact-match, lower-bound, upper-bound, and range syntax.

## Test/Build Signals
- This artifact contributes to `RunCMake/find_package` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `set()`, `find_package()` indicates whether the file contributes at configure time, script time, or post-build verification time.
