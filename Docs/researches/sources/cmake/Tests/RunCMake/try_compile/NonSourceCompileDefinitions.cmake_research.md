# Research: sources/cmake/Tests/RunCMake/try_compile/NonSourceCompileDefinitions.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `try_compile`.
- Key variables/properties: `RESULT`, `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_CURRENT_SOURCE_DIR`, `COMPILE_DEFINITIONS`, `DEF`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `try_compile()`.

## Dependencies
- Local file dependencies visible from the same subset: `NonSourceCompileDefinitions-result.txt`, `NonSourceCompileDefinitions-stderr.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `NonSourceCompileDefinitions-result.txt`, `NonSourceCompileDefinitions-stderr.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
