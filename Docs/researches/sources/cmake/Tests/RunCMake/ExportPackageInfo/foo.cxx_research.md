# Research: sources/cmake/Tests/RunCMake/ExportPackageInfo/foo.cxx

## Purpose
Implements a tiny fixture source used to create predictable target/link behavior inside the test suite. RunCMake suite covering export(PACKAGE_INFO) validation, metadata, dependencies, config emission, and failure modes. Representative cases: BadArgs0, BadArgs1, BadArgs2, BadArgs3, BadName, DuplicateOutput.

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
Control flow is intentionally linear and local: helper functions return deterministic values to make link/runtime assertions stable.

## Dependencies
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/ExportPackageInfo/CompileOnly.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/CompileOnlyRecursive.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/Config.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/DependsMultipleCommon.cmake`, `sources/cmake/Tests/RunCMake/ExportPackageInfo/EmptyConfig.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/ExportPackageInfo` rather than by the source file alone.

## Integration Points
- Integrated into the `ExportPackageInfo` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
- Exported symbol set is intentionally small (foo), which keeps golden outputs stable across toolchains.
