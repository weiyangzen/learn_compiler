# Research: sources/cmake/Tests/RunCMake/CpsExportImportInstall/libb/libb.c

## Purpose
Implements a tiny fixture source used to create predictable target/link behavior inside the test suite. RunCMake scenario exercising install-tree export(PACKAGE_INFO) and consumer import resolution. Representative cases: ${test}, ${test}-build, ${test}-install.

## Important APIs/Data Structures
- Defined functions: `__declspec`.
- Included headers/modules: `liba.h`.

## Control Flow
Control flow is intentionally linear and local: helper functions return deterministic values to make link/runtime assertions stable.

## Dependencies
- Compile-time dependencies: `liba.h`.
- Referenced from sibling suite files such as `sources/cmake/Tests/RunCMake/CpsExportImportInstall/TestLibrary.cmake`.
- Build participation is defined by CMake fixture scripts in `sources/cmake/Tests/RunCMake/CpsExportImportInstall/libb` rather than by the source file alone.

## Integration Points
- Integrated into the `CpsExportImportInstall` scenario as a fixture compilation unit, with target wiring declared by sibling CMake scripts.

## Risks
- Fixture sources are intentionally tiny, so they validate toolchain wiring better than they validate realistic program behavior.

## Test/Build Signals
- Placement under `Tests/RunCMake` marks the file as a compile/link fixture for automated regression scenarios.
- Exported symbol set is intentionally small (__declspec), which keeps golden outputs stable across toolchains.
