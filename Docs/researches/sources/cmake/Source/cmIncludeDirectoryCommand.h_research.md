# Research: sources/cmake/Source/cmIncludeDirectoryCommand.h

## Purpose
Declares the command handler for `include_directories()`.

## Important APIs/Data Structures
- `bool cmIncludeDirectoryCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
- The interface uses simple string arguments and mutable execution status, matching other command handlers in this part of CMake.

## Control Flow
The header provides the registration-facing entry point only; parsing of `BEFORE`/`AFTER`/`SYSTEM` and path normalization occur in the implementation file.

## Dependencies
Only standard string/vector headers and `cmExecutionStatus` are required here.

## Integration Points
Used by the command dispatcher to route `include_directories` calls into the makefile mutation logic.

## Risks
Any signature change would affect command registration and tests, but the header itself carries little algorithmic risk.

## Test/Build Signals
Compilation signal is trivial. Functional signal depends on tests of include-directory ordering and path normalization.
