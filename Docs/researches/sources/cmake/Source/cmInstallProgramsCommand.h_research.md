# Research: sources/cmake/Source/cmInstallProgramsCommand.h

## Purpose
Declares the legacy `install_programs()` command handler.

## Important APIs/Data Structures
- `bool cmInstallProgramsCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`

## Control Flow
The header exposes the command entry point; the implementation converts historical command forms into modern install generators.

## Dependencies
Requires only standard string/vector headers and `cmExecutionStatus`.

## Integration Points
Used by the command dispatcher to preserve backward compatibility with old install syntax.

## Risks
Low interface complexity, but compatibility obligations are high because the command exists for legacy projects.

## Test/Build Signals
Compile-time signal is minimal. Real signal comes from compatibility tests for old install-programs signatures.
