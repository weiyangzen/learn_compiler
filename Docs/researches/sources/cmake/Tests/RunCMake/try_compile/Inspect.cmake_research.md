# Research: sources/cmake/Tests/RunCMake/try_compile/Inspect.cmake

## Purpose
This script defines one focused RunCMake case for `try_compile()` behavior within RunCMake `try_compile()` coverage. It exists to drive a narrow success/failure scenario and to expose the resulting diagnostics or configure-log data to the golden files in the same directory.

## Important APIs/Data Structures
- Core CMake commands: `enable_language`, `if`, `endif`, `set`, `foreach`, `string`, `endforeach`, `file`.
- Key variables/properties: `info`, `CXX`, `OBJC`, `OBJCXX`, `CMAKE_C_COMPILER_ID`, `CMAKE_C_COMPILER_VERSION`, `CMAKE_C_STANDARD_DEFAULT`, `CMAKE_CXX_COMPILER_ID`.
- The main data structure is the ordered argument list passed into the invoked commands; this matters for generator expressions, result variables, and policy toggles.

## Control Flow
Execution is top-down: it starts with `enable_language()`, then `enable_language()`, then continues through `if()`, `enable_language()`, `enable_language()`, `endif()`. The main branching points are 2 `if()` blocks, 1 `foreach()` block.

## Dependencies
- Local file dependencies visible from the same subset: `Inspect-config.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.

## Integration Points
- The script is executed by RunCMake through a generated top-level `CMakeLists.txt` and compared against sibling golden files.
- Closest same-subset handoff points: `Inspect-config.txt`, `ConfigureLog-config.txt`, `ConfigureLog-stdout.txt`, `ConfigureLog-test.c`, `ConfigureLog.cmake`, `CopyFileConfig.cmake`.
- At the suite level, it contributes to RunCMake `try_compile()` coverage.

## Risks
- Most scripts are intentionally narrow but still depend on policy defaults, compiler availability, generator semantics, and command-line diagnostics that can drift across platforms.

## Test/Build Signals
- The relevant signal is whether CMake accepts the script and whether parent harness logic observes the expected side effects.
