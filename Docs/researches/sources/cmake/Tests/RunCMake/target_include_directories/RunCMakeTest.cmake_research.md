# Research: sources/cmake/Tests/RunCMake/target_include_directories/RunCMakeTest.cmake

## Purpose
Small dispatcher for include-directory ordering and empty keyword argument handling around `target_include_directories(...)`.

## Important APIs/Data Structures
Uses `run_cmake(...)` to execute named scenarios for default, BEFORE, AFTER, and empty-keyword behavior.

## Control Flow
Loads the common RunCMake helpers and dispatches each scenario file by basename with no local helper macros.

## Dependencies
Depends on `RunCMake` and the sibling scenario scripts referenced by name.

## Integration Points
Supplies the suite entry point for this narrow include-directory regression set.

## Risks
Because coverage is small and configure-oriented, a missing scenario here materially reduces confidence in include ordering semantics.

## Test/Build Signals
Diagnostic-focused signal for argument parsing and property ordering.
