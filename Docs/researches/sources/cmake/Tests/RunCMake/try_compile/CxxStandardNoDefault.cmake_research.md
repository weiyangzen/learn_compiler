# Research: sources/cmake/Tests/RunCMake/try_compile/CxxStandardNoDefault.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `include`, `enable_language`, `try_compile`, `if`, `message`, `endif`.
- Key variables/properties: `CMAKE_CURRENT_SOURCE_DIR`, `CXX`, `CXX_STANDARD`, `OUTPUT_VARIABLE`, `NOT`, `FATAL_ERROR`.
- Referenced sibling fixtures: `src.c`, `src.cxx`.

## Control Flow
Execution is top-down: it starts with `include()`, then `enable_language()`, then continues through `try_compile()`, `if()`, `message()`, `endif()`. The main branching points are 1 `if()` block.

## Dependencies
- Included CMake modules/fragments: `${CMAKE_CURRENT_SOURCE_DIR}/${try_compile_DEFS}`.
- Local file dependencies visible from the same subset: `src.c`, `src.cxx`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`, `CopyFileErrorNoCopyFile-result.txt`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`, `CopyFileErrorNoCopyFile-result.txt`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
