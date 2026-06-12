# Research: sources/cmake/Tests/RunCMake/install/EXPORT-SystemInclude-check.cmake

## Purpose
- This file is a small test fixture whose role is defined mostly by its location and name within a `RunCMake` scenario.
- It supports a targeted regression by providing stable input data to nearby CMake scripts and harness checks.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `RunCMake_check_file()`.
- Notable variables or symbolic tokens present in the file: `INTERFACE_INCLUDE_DIRECTORIES`, `INTERFACE_SYSTEM_INCLUDE_DIRECTORIES`.

## Control Flow
- The script is mostly declarative and relies on command evaluation order from top to bottom.
- The script generally runs after configure/build/install steps and turns observed filesystem state into a test pass or failure signal.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/install` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/install/EXPORT-Component-stdout.txt`, `sources/cmake/Tests/RunCMake/install/EXPORT-Component.cmake`, `sources/cmake/Tests/RunCMake/install/EXPORT-FindDependencyExport-all-check.cmake`, `sources/cmake/Tests/RunCMake/install/EXPORT-FindDependencyExport-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/install` harness, which executes or references this file as part of an isolated regression scenario.
- It integrates with configure/build/install phases; later check scripts validate the installed tree or generated install script side effects.

## Risks
- Install tests can fail for reasons unrelated to the local script, such as generator-specific install script generation, filesystem permissions, or platform RPATH behavior.

## Test/Build Signals
- This artifact contributes to `RunCMake/install` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `RunCMake_check_file()` indicates whether the file contributes at configure time, script time, or post-build verification time.
