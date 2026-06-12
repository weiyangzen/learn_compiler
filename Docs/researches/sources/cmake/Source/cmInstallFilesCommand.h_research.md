# Research: sources/cmake/Source/cmInstallFilesCommand.h

## Purpose
Declares the legacy `install_files()` command handler.

## Important APIs/Data Structures
- `bool cmInstallFilesCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`

## Control Flow
The header exposes a single command function that translates historical install-files syntax into install generators in the implementation file.

## Dependencies
Only standard string/vector types and `cmExecutionStatus` are needed here.

## Integration Points
Used by command registration for backward-compatible command support.

## Risks
The interface is simple, but the command preserves legacy syntax, so compatibility pressure is high even when the implementation evolves.

## Test/Build Signals
Compile-time signal is small. Real confidence comes from compatibility tests covering old `install_files` signatures.
