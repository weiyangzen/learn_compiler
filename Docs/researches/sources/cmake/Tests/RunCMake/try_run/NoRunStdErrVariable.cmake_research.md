# Research: sources/cmake/Tests/RunCMake/try_run/NoRunStdErrVariable.cmake

## Purpose
This script defines one focused RunCMake case for `try_run()` behavior within RunCMake `try_run()` coverage. It drives compilation and execution state so the harness can validate result variables and emitted output.

## Important APIs/Data Structures
- Core CMake commands: `include`, `try_run`.
- Key variables/properties: `CMAKE_CURRENT_SOURCE_DIR`, `RUN_RESULT`, `COMPILE_RESULT`, `WORKING_DIRECTORY`, `CMAKE_CURRENT_BINARY_DIR`, `RUN_OUTPUT_STDERR_VARIABLE`.
- Referenced sibling fixtures: `src.c`.

## Control Flow
Execution is top-down: it starts with `include()`, then `try_run()`.

## Dependencies
- Included CMake modules/fragments: `${CMAKE_CURRENT_SOURCE_DIR}/${try_compile_DEFS}`.
- Local file dependencies visible from the same subset: `src.c`, `NoRunStdErrVariable-result.txt`, `NoRunStdErrVariable-stderr.txt`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `NoRunStdErrVariable-result.txt`, `NoRunStdErrVariable-stderr.txt`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
