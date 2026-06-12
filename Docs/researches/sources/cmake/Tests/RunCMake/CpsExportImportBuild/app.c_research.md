# Research: sources/cmake/Tests/RunCMake/CpsExportImportBuild/app.c

## Purpose
Implements a tiny fixture source used to create predictable target/link behavior inside the test suite. RunCMake scenario exercising export(PACKAGE_INFO) and CPS-style build-tree export/import wiring. Representative cases: ${test}, ${test}-build.

## Important APIs/Data Structures
- Defined functions: `main`.
- Included headers/modules: `libb.h`, `stdio.h`.

## Control Flow
Control flow is centered on `main`, typically returning a constant or delegating to one tiny helper so the build system feature under test remains the primary variable.

## Dependencies
- Compile-time dependencies: `libb.h`, `stdio.h`.
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/CpsExportImportBuild/TestExecutable.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/CpsExportImportBuild` rather than by the source file alone.

## Integration Points
- Integrated into the `CpsExportImportBuild` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
- Exported symbol set is intentionally small (main), which keeps golden outputs stable across toolchains.
