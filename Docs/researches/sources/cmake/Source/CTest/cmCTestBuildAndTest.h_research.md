# Research: sources/cmake/Source/CTest/cmCTestBuildAndTest.h

## Purpose
Declares the stateful helper used by `ctest --build-and-test` to manage configure, build, and optional test execution.

## Important APIs/Data Structures
- Public entry point `int Run()`.
- Private helpers `RunCMake(cmake*)` and `RunTest(...)`.
- Holds configuration/build/test state including generator settings, source/binary dirs, project name, targets, command arguments, flags like `BuildNoClean`/`BuildNoCMake`/`BuildTwoConfig`, and a global `Timeout`.
- Stores owning `cmCTest* CTest`.

## Control Flow
The field set shows that one object accumulates all CLI-derived state before `Run()` executes the full pipeline. Separate helpers for configure and test hint that the build phase is handled through CMake generator APIs directly in `Run()`.

## Dependencies
- Forward declarations for `cmake` and `cmCTest`.
- `cmDuration` and STL strings/vectors.

## Integration Points
- `friend class cmCTest` indicates the owning `cmCTest` object is responsible for populating private fields before execution.
- The class acts as a bridge between parsed CLI options and lower-level CMake/CTest execution helpers.

## Risks
- Because state is mutable and mostly private, correctness depends on `cmCTest` populating a coherent combination of fields before `Run()`.
- Many booleans and path strings interact, so invalid combinations are possible without type-level protection.

## Test/Build Signals
Validation should include construction/population from `cmCTest`, success/failure returns from `Run()`, and combinations of flags like `BuildNoCMake`, `BuildTwoConfig`, and target/test command settings.
