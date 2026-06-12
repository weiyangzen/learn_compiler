# Research: sources/cmake/Tests/RunCMake/try_run/old_and_new_signature_tests.cmake

## Purpose
This script defines one focused RunCMake case for `try_run()` behavior within RunCMake `try_run()` coverage. It drives compilation and execution state so the harness can validate result variables and emitted output.

## Important APIs/Data Structures
- Core CMake commands: `run_cmake`.
- Key variables/properties: `SOURCES`, `MUST`, `CMAKE_CURRENT_SOURCE_DIR`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `run_cmake()`, then `run_cmake()`, then continues through `run_cmake()`, `run_cmake()`, `run_cmake()`, `run_cmake()`.

## Dependencies
- Local file dependencies visible from the same subset: `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
