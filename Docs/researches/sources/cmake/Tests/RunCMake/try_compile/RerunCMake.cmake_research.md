# Research: sources/cmake/Tests/RunCMake/try_compile/RerunCMake.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `message`, `enable_language`, `try_compile`.
- Key variables/properties: `CMAKE_CURRENT_BINARY_DIR`, `SOURCES`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `message()`, then `enable_language()`, then continues through `try_compile()`, `message()`.

## Dependencies
- Local file dependencies visible from the same subset: `RerunCMake-nowork-ninja-no-console-stdout.txt`, `RerunCMake-rerun-ninja-no-console-stdout.txt`, `RerunCMake-rerun-stderr.txt`, `RerunCMake-rerun-stdout.txt`, `RerunCMake-stderr.txt`, `RerunCMake-stdout.txt`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `RerunCMake-nowork-ninja-no-console-stdout.txt`, `RerunCMake-rerun-ninja-no-console-stdout.txt`, `RerunCMake-rerun-stderr.txt`, `RerunCMake-rerun-stdout.txt`, `RerunCMake-stderr.txt`, `RerunCMake-stdout.txt`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
