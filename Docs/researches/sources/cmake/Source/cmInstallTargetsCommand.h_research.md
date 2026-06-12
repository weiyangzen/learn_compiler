# Research: sources/cmake/Source/cmInstallTargetsCommand.h

## Purpose
Declares the entry point for the legacy `install_targets` command parser.

## Important APIs/Data Structures
- `bool cmInstallTargetsCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
- The signature matches other CMake command handlers: raw argument vector plus mutable execution status.

## Control Flow
The header exposes a single command-style function, so all behavior is implementation-driven and invoked from the command-dispatch layer.

## Dependencies
Depends on `<string>`, `<vector>`, and forward-declares `cmExecutionStatus`.

## Integration Points
This declaration plugs directly into the CMake command table. It is part of the old install-command surface rather than the richer generator classes.

## Risks
Because the API is only a free function with raw strings, all semantic validation happens at runtime in the implementation.

## Test/Build Signals
The narrow surface suggests tests should focus on parser behavior and execution-status error reporting.
