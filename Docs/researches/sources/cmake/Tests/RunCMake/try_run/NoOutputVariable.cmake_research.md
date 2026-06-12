# Research: sources/cmake/Tests/RunCMake/try_run/NoOutputVariable.cmake

## Purpose
This script defines one focused RunCMake case for `try_run()` behavior within RunCMake `try_run()` coverage. It drives compilation and execution state so the harness can validate result variables and emitted output.

## Important APIs/Data Structures
- Core CMake commands: `try_run`.
- Key variables/properties: `RUN_RESULT`, `COMPILE_RESULT`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `OUTPUT_VARIABLE`.
- Referenced sibling fixtures: `src.c`.

## Control Flow
Execution is top-down: it starts with `try_run()`.

## Dependencies
- Local file dependencies visible from the same subset: `src.c`, `NoOutputVariable-result.txt`, `NoOutputVariable-stderr.txt`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `NoOutputVariable-result.txt`, `NoOutputVariable-stderr.txt`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
