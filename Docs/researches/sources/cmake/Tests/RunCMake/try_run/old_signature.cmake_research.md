# Research: sources/cmake/Tests/RunCMake/try_run/old_signature.cmake

## Purpose
This script defines one focused RunCMake case for `try_run()` behavior within RunCMake `try_run()` coverage. It drives compilation and execution state so the harness can validate result variables and emitted output.

## Important APIs/Data Structures
- Core CMake commands: `set`.
- Key variables/properties: `try_compile_bindir_or_SOURCES`, `try_compile_redundant_SOURCES`, `CMAKE_CURRENT_BINARY_DIR`, `SOURCES`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `set()`, then `set()`.

## Dependencies
- Local file dependencies visible from the same subset: `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
