# Research: sources/cmake/Tests/RunCMake/try_compile/TopIncludes.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `enable_language`, `set`, `try_compile`, `set_property`.
- Key variables/properties: `CMAKE_PROJECT_TOP_LEVEL_INCLUDES`, `CMAKE_CURRENT_LIST_DIR`, `PROJECT`, `SOURCE_DIR`, `LOG_DESCRIPTION`, `GLOBAL`, `PROPERTY`, `PROPAGATE_TOP_LEVEL_INCLUDES_TO_TRY_COMPILE`.
- Referenced sibling fixtures: `include_error.cmake`, `include_pass1.cmake`, `include_pass2.cmake`, `src.c`.

## Control Flow
Execution is top-down: it starts with `enable_language()`, then `set()`, then continues through `try_compile()`, `set_property()`, `set()`, `try_compile()`.

## Dependencies
- Local file dependencies visible from the same subset: `include_error.cmake`, `include_pass1.cmake`, `include_pass2.cmake`, `src.c`, `TopIncludes-config.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `TopIncludes-config.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
