# Research: sources/cmake/Tests/RunCMake/try_compile/old_and_new_signature_tests.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `run_cmake`, `if`, `elseif`, `endif`, `set`.
- Key variables/properties: `ninja`, `SOURCES`, `MUST`, `CMAKE_CURRENT_SOURCE_DIR`, `CMAKE_C_STANDARD_DEFAULT`, `DEFINED`, `CMAKE_OBJC_STANDARD_DEFAULT`, `CMAKE_CXX_STANDARD_DEFAULT`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `run_cmake()`, then `run_cmake()`, then continues through `run_cmake()`, `run_cmake()`, `run_cmake()`, `run_cmake()`. The main branching points are 9 `if()` blocks.

## Dependencies
- Local file dependencies visible from the same subset: `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`, `CopyFileErrorNoCopyFile-result.txt`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`, `CopyFileErrorNoCopyFile-result.txt`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
