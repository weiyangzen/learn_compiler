# Research: sources/cmake/Source/cmFunctionCommand.h

## Purpose
Declares the procedural entry point for CMake's `function()` block command.

## Important APIs/Data Structures
- Exports `bool cmFunctionCommand(std::vector<std::string> const&, cmExecutionStatus&)`.
- Uses `cmExecutionStatus` as the execution context and standard strings/vectors for raw arguments.

## Control Flow
- The header indicates that `function()` is handled as a command callback rather than a dedicated class type.
- Since `function()` opens a block, the implementation is expected to install a blocker and defer actual body handling.

## Dependencies
- Minimal declaration-only dependency surface: standard containers plus a forward declaration of `cmExecutionStatus`.

## Integration Points
- Hooks into CMake's command table as the implementation for `function`.
- Pairs with `cmFunctionBlocker` and `cmState` registration logic in the implementation.

## Risks
- Low declaration risk; changes mainly need to preserve compatibility with command-dispatch registration.

## Test/Build Signals
- Build verification is that the command symbol remains available with the expected signature.
- Behavioral testing belongs in the implementation path.
