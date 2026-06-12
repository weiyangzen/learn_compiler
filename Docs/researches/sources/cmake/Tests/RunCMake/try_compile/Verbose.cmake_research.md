# Research: sources/cmake/Tests/RunCMake/try_compile/Verbose.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `enable_language`, `try_compile`, `string`, `if`, `message`, `endif`.
- Key variables/properties: `COMPILE_RESULT`, `SOURCES`, `CMAKE_CURRENT_SOURCE_DIR`, `COMPILE_DEFINITIONS`, `DEXAMPLE_DEFINITION`, `OUTPUT_VARIABLE`, `REPLACE`, `NOT`.
- Referenced sibling fixtures: `Verbose.c`.

## Control Flow
Execution is top-down: it starts with `enable_language()`, then `try_compile()`, then continues through `string()`, `if()`, `message()`, `endif()`. The main branching points are 2 `if()` blocks.

## Dependencies
- Local file dependencies visible from the same subset: `Verbose.c`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `Verbose.c`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
