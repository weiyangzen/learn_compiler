# Research: sources/cmake/Tests/RunCMake/try_compile/ProjectVars.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `cmake_minimum_required`, `enable_language`, `set`, `try_compile`, `message`.
- Key variables/properties: `CMAKE_LINKER_TYPE`, `CMAKE_C_USING_LINKER_abc123`, `CMAKE_C_USING_LINKER_Hi_There`, `CMAKE_ASM_NASM_USING_LINKER_custom`, `CMAKE_ASM-ATT_USING_LINKER_custom`, `VERSION`, `DEFAULT`, `CMAKE_ASM`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `cmake_minimum_required()`, then `enable_language()`, then continues through `set()`, `set()`, `set()`, `set()`.

## Dependencies
- Local file dependencies visible from the same subset: `ProjectVars-stdout.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `ProjectVars-stdout.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
