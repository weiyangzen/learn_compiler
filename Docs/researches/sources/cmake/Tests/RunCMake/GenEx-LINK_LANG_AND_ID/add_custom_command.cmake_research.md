# Research: sources/cmake/Tests/RunCMake/GenEx-LINK_LANG_AND_ID/add_custom_command.cmake

## Purpose
- Defines a focused RunCMake fixture that exercises one generator-expression or command-usage scenario. The file is usually included by a harness `CMakeLists.txt` and is expected either to configure cleanly or emit a controlled diagnostic.

## Important APIs/Data Structures
- Primary CMake commands: `add_custom_target()`, `add_custom_command()`.
- Generator expressions referenced include `$<LINK_LANG_AND_ID:...>`.

## Control Flow
- Execution is declarative: commands are processed in file order during configure/generate, with later `set(...)`, property assignments, or `file(GENERATE ...)` calls depending on values established earlier in the script.
- Custom commands/targets turn generator-expression evaluation into observable build-time output so the fixture can assert expansion results beyond plain configure diagnostics.

## Dependencies
- Depends primarily on CMake built-in commands, the active test generator, and the surrounding RunCMake harness conventions.

## Integration Points
- Integrates with the `GenEx-LINK_LANG_AND_ID` fixture directory, where sibling expectation files and helper sources define the observed success/failure contract for this case.

## Risks
- These fixtures are sensitive to generator-expression parsing and context rules; upstream behavior changes can invalidate both successful expansions and exact failure wording.

## Test/Build Signals
- Test/build signal is the configure/generate result captured by the RunCMake driver and compared against sibling `-result.txt`, `-stderr.txt`, `-stdout.txt`, or `-check.cmake` files when present.
