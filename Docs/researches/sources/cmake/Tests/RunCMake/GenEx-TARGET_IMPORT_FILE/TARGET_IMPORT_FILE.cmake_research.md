# Research: sources/cmake/Tests/RunCMake/GenEx-TARGET_IMPORT_FILE/TARGET_IMPORT_FILE.cmake

## Purpose
- Defines a focused RunCMake fixture that exercises one generator-expression or command-usage scenario. The file is usually included by a harness `CMakeLists.txt` and is expected either to configure cleanly or emit a controlled diagnostic.

## Important APIs/Data Structures
- Primary CMake commands: `enable_language()`, `set()`, `macro()`, `string()`, `add_library()`, `add_executable()`, `list()`, `file()`.
- Additional commands/macros observed: `if()`, `endif()`, `endmacro()`, `check_value()`.
- Generator expressions referenced include `$<CONFIG:...>`, `$<IF:...>`, `$<IN_LIST:...>`, `$<PLATFORM_ID:...>`, `$<TARGET_IMPORT_FILE:...>`, `$<TARGET_LINKER_FILE:...>`, `$<TARGET_LINKER_IMPORT_FILE:...>`, `$<TARGET_LINKER_LIBRARY_FILE:...>`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.

## Dependencies
- Depends primarily on CMake built-in commands, the active test generator, and the surrounding RunCMake harness conventions.

## Integration Points
- Integrates with the `GenEx-TARGET_IMPORT_FILE` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.
- Integrates with CMake target properties and generator-expression evaluation paths, so changes here can affect configure-time validation, generated build rules, or transitive usage requirements.

## Risks
- These fixtures are sensitive to generator-expression parsing and context rules; upstream behavior changes can invalidate both successful expansions and exact failure wording.

## Test/Build Signals
- Test/build signal is the configure/generate result captured by the RunCMake driver and compared against sibling `-result.txt`, `-stderr.txt`, `-stdout.txt`, or `-check.cmake` files when present.
