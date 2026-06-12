# Research: sources/cmake/Tests/RunCMake/try_compile/PlatformVariables.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `enable_language`, `set`, `try_compile`, `if`, `message`, `endif`, `file`.
- Key variables/properties: `CMAKE_TRY_COMPILE_PLATFORM_VARIABLES`, `MY_CUSTOM_VARIABLE`, `SOME_VALUE`, `CMAKE_CURRENT_BINARY_DIR`, `SOURCES`, `CMAKE_CURRENT_SOURCE_DIR`, `OUTPUT_VARIABLE`, `NOT`.
- Referenced sibling fixtures: `src.c`.

## Control Flow
Execution is top-down: it starts with `enable_language()`, then `set()`, then continues through `set()`, `try_compile()`, `if()`, `message()`. The main branching points are 2 `if()` blocks.

## Dependencies
- Local file dependencies visible from the same subset: `src.c`, `PlatformVariables-stderr.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `PlatformVariables-stderr.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
