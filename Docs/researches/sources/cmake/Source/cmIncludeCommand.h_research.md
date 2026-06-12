# Research: sources/cmake/Source/cmIncludeCommand.h

## Purpose
Declares the `include()` command handler and documents it as the CMake analogue of textual inclusion.

## Important APIs/Data Structures
- `bool cmIncludeCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
- Interface consumes already-expanded string arguments rather than raw listfile tokens.

## Control Flow
The header exposes a single command function. The implementation behind it resolves modules/files and mutates the provided execution status.

## Dependencies
Uses only `std::string`, `std::vector`, and the forward declaration of `cmExecutionStatus`.

## Integration Points
Included by the command-registration layer that binds the `include` keyword to this handler.

## Risks
The narrow signature hides substantial behavior, so compatibility depends on callers preserving argument ordering and modifiers exactly as parsed by the language front-end.

## Test/Build Signals
Build signal is minimal. Effective validation comes from include/module resolution tests, because the header itself is just the stable command contract.
