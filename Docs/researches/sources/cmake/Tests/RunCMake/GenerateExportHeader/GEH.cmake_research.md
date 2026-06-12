# Research: sources/cmake/Tests/RunCMake/GenerateExportHeader/GEH.cmake

## Purpose
- Defines a focused RunCMake fixture that exercises one generator-expression or command-usage scenario. The file is usually included by a harness `CMakeLists.txt` and is expected either to configure cleanly or emit a controlled diagnostic.

## Important APIs/Data Structures
- Primary CMake commands: `cmake_policy()`, `include()`, `set()`, `macro()`, `message()`, `check_cxx_compiler_flag()`, `add_subdirectory()`, `list()`, `string()`, `add_executable()`, `target_link_libraries()`, `target_compile_definitions()`.
- Additional commands/macros observed: `cmake_diagnostic()`, `project()`, `if()`, `endif()`, `endmacro()`, `else()`, `add_compiler_export_flags()`, `include_directories()`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.

## Dependencies
- Depends primarily on CMake built-in commands, the active test generator, and the surrounding RunCMake harness conventions.

## Integration Points
- Integrates with the `GenerateExportHeader` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.
- Integrates with CMake target properties and generator-expression evaluation paths, so changes here can affect configure-time validation, generated build rules, or transitive usage requirements.

## Risks
- Policy-sensitive behavior is encoded directly, so default-policy changes across CMake versions may alter semantics or diagnostics.

## Test/Build Signals
- Test/build signal is the configure/generate result captured by the RunCMake driver and compared against sibling `-result.txt`, `-stderr.txt`, `-stdout.txt`, or `-check.cmake` files when present.
