# Research: sources/cmake/Tests/RunCMake/try_run/LinkerLanguage.cmake

## Purpose
This script defines one focused RunCMake case for `try_run()` behavior within RunCMake `try_run()` coverage. It drives compilation and execution state so the harness can validate result variables and emitted output.

## Important APIs/Data Structures
- Core CMake commands: `enable_language`, `set`, `if`, `else`, `endif`, `elseif`, `try_run`, `message`.
- Key variables/properties: `lib_name`, `undef_flag`, `CMAKE_TRY_COMPILE_TARGET_TYPE`, `CXX`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_STATIC_LIBRARY_PREFIX`, `CMAKE_STATIC_LIBRARY_SUFFIX`, `CMAKE_SYSTEM_NAME`.
- Referenced sibling fixtures: `lib.c`, `lib.cxx`.

## Control Flow
Execution is top-down: it starts with `enable_language()`, then `enable_language()`, then continues through `set()`, `if()`, `if()`, `set()`. The main branching points are 4 `if()` blocks.

## Dependencies
- Local file dependencies visible from the same subset: `lib.c`, `lib.cxx`, `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `BadLinkLibraries-result.txt`, `BadLinkLibraries-stderr.txt`, `BadLinkLibraries.cmake`, `BinDirEmpty-result.txt`, `BinDirEmpty-stderr.txt`, `BinDirEmpty.cmake`.
- At the suite level, it contributes to RunCMake `try_run()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
