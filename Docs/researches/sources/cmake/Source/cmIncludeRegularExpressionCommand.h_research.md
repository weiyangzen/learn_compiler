# Research: sources/cmake/Source/cmIncludeRegularExpressionCommand.h

## Purpose
Declares the `include_regular_expression()` command handler.

## Important APIs/Data Structures
- `bool cmIncludeRegularExpressionCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`

## Control Flow
The header exposes a single setter-style command entry point used by the command dispatcher.

## Dependencies
Depends only on standard string/vector headers and the forward declaration of `cmExecutionStatus`.

## Integration Points
Command registration uses this declaration to connect the language command to makefile regex state updates.

## Risks
Low-risk interface, but any signature drift would affect command-table wiring.

## Test/Build Signals
Compile-time signal is trivial. Real validation comes from command argument tests and downstream include scanning that consumes the regex settings.
