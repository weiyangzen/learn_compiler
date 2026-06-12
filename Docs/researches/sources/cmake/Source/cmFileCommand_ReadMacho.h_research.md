# Research: sources/cmake/Source/cmFileCommand_ReadMacho.h

## Purpose
This header declares the helper handler used by the main `file()` command implementation for the `READ_MACHO` subcommand.

## Important APIs/Data Structures
- `HandleReadMachoCommand(std::vector<std::string> const& args, cmExecutionStatus& status)` is the only declaration.
- The interface mirrors other CMake subcommand handlers: raw argument list plus mutable execution status.

## Control Flow
- No executable logic lives in the header.
- `cmFileCommand.cxx` includes this declaration and dispatches `READ_MACHO` calls into the implementation file.

## Dependencies
- Includes only `<string>` and `<vector>`.
- Forward-declares `cmExecutionStatus`, which keeps the interface boundary light.

## Integration Points
- This header is the explicit bridge between the generic `file()` dispatcher and the Mach-O-specific handler implementation.
- It allows the Mach-O logic to stay in a separate translation unit while still being registered in the subcommand table.

## Risks
- Signature drift between this declaration and the implementation would break compilation or linkage.
- Because this is a thin declaration-only file, correctness depends almost entirely on the implementation and the dispatcher registration staying aligned.

## Test/Build Signals
- Build verification is declaration/definition compatibility.
- Functional coverage comes indirectly from `file(READ_MACHO ...)` tests.
