# Research: sources/cmake/Tests/RunCMake/try_compile/ISPCDuplicateTargetNinja.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `include`, `enable_language`, `set`, `try_compile`, `message`, `if`, `endif`.
- Key variables/properties: `CMAKE_ISPC_INSTRUCTION_SETS`, `CMAKE_CURRENT_SOURCE_DIR`, `ISPC`, `OUTPUT_VARIABLE`, `NOT`, `FATAL_ERROR`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `include()`, then `enable_language()`, then continues through `set()`, `try_compile()`, `message()`, `if()`. The main branching points are 1 `if()` block.

## Dependencies
- Included CMake modules/fragments: `${CMAKE_CURRENT_SOURCE_DIR}/${try_compile_DEFS}`.
- Local file dependencies visible from the same subset: `ISPCDuplicateTargetNinja-result.txt`, `ISPCDuplicateTargetNinja-stderr.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `ISPCDuplicateTargetNinja-result.txt`, `ISPCDuplicateTargetNinja-stderr.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The file directly drives configure/build probes, so success is visible through result variables and golden stderr/stdout/config fixtures.
