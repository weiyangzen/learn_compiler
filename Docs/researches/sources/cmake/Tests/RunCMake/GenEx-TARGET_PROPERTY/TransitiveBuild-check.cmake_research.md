# Research: sources/cmake/Tests/RunCMake/GenEx-TARGET_PROPERTY/TransitiveBuild-check.cmake

## Purpose
- Defines a focused RunCMake fixture that exercises one generator-expression or command-usage scenario. The file is usually included by a harness `CMakeLists.txt` and is expected either to configure cleanly or emit a controlled diagnostic.

## Important APIs/Data Structures
- Primary CMake commands: `set()`, `string()`, `file()`, `message()`.
- Additional commands/macros observed: `if()`, `endif()`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.
- `file(GENERATE ...)` defers materialization of generated content until generation time, which is important because many tested expressions are valid only in generator context rather than immediate configure context.

## Dependencies
- Depends primarily on CMake built-in commands, the active test generator, and the surrounding RunCMake harness conventions.

## Integration Points
- Integrates with the `GenEx-TARGET_PROPERTY` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.

## Risks
- Primary risk is brittle coupling to exact test harness behavior and to platform/generator-specific semantics exercised by the fixture.

## Test/Build Signals
- Test/build signal is the configure/generate result captured by the RunCMake driver and compared against sibling `-result.txt`, `-stderr.txt`, `-stdout.txt`, or `-check.cmake` files when present.
