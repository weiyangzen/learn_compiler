# Research: sources/cmake/Source/cmSubdirCommand.h

## Purpose
`cmSubdirCommand.h` declares the implementation entrypoint for the legacy `subdirs(...)` CMake command.

## Important APIs/Data Structures
- `bool cmSubdirCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
  - follows the standard command signature used throughout CMake's source command layer.
- No additional classes, enums, or state are declared here.

## Control Flow
- The header contains no executable logic.
- The signature implies a command-style lifecycle:
  - consume parsed command arguments,
  - interact with the active `cmMakefile` through `cmExecutionStatus`,
  - return success/failure as a boolean.

## Dependencies
- `cmConfigure.h` for build configuration.
- `<string>` and `<vector>` for the argument container type.
- Forward declaration of `cmExecutionStatus` to avoid pulling in heavy headers.

## Integration Points
- Included by command registration code that binds the CMake-language `subdirs` keyword to its implementation.
- Paired directly with `cmSubdirCommand.cxx`, which contains all behavior and filesystem interaction.
- The minimal declaration keeps compile coupling low for any translation unit that only needs the symbol.

## Risks
- As with other command headers in this layer, the entire behavioral contract is hidden behind a single function symbol, so callers must already understand the command execution conventions.
- Any future signature change would be invasive because this interface is the registration boundary.
- The lack of richer type structure reflects the command's legacy procedural design.

## Test/Build Signals
- The tiny interface and forward declaration pattern are build signals that this command is expected to be referenced broadly with minimal include overhead.
- There are no compile-time feature guards here; all compatibility branching lives in the implementation.
