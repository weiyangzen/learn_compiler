# Research: sources/cmake/Tests/RunCMake/ExportImport/foo.c

## Purpose
Implements a tiny fixture source used to create predictable target/link behavior inside the test suite. RunCMake suite checking target export/import fidelity for interfaces, dependencies, and metadata properties. Representative cases: ${case}-export, ${case}-export-build, ${case}-export-install, ${case}-import, ${case}-import-build.

## Important APIs/Data Structures
- Defined functions: `__declspec`.

## Control Flow
Control flow is intentionally linear and local: helper functions return deterministic values to make link/runtime assertions stable.

## Dependencies
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/ExportImport/BuildInstallInterfaceGenex-export.cmake`, `sources/cmake/Tests/RunCMake/ExportImport/SharedDep-export.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/ExportImport` rather than by the source file alone.

## Integration Points
- Integrated into the `ExportImport` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
- Exported symbol set is intentionally small (__declspec), which keeps golden outputs stable across toolchains.
