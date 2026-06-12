# Research: sources/cmake/Tests/ExternalProjectSourceSubdirNotCMake/Example/subdir/Makefile

## Purpose
Supplies a non-CMake build entry point used by the `subdir` external-project test to validate subdirectory handling against a foreign build system.

## Important APIs/Data Structures
- make target `all`

## Control Flow
Execution follows standard make target resolution: default rules select a target, prerequisite ordering drives command execution, and the file exists to give the external-project test something non-CMake to invoke.

## Dependencies
- No explicit dependencies are declared inside this file; most coupling is imposed by the surrounding test harness.

## Integration Points
- Referenced by `sources/cmake/Tests/ExportImport/Import/A/CMakeLists.txt`

## Risks
- The artifact is intentionally tiny, which is good for isolation but means failures often reflect surrounding CMake wiring rather than the file itself.

## Test/Build Signals
- Build feedback is mostly structural: the file exists so the surrounding test can assert that generation, discovery, or dependency scanning behaves as expected.
