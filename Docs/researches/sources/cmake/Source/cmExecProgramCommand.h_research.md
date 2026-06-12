# Research: sources/cmake/Source/cmExecProgramCommand.h

## Purpose
Declares the legacy `exec_program()` command entry point.

## Important APIs/Data Structures
- `bool cmExecProgramCommand(std::vector<std::string> const& args, cmExecutionStatus& status);`
- The comment notes the historical framing of the command as a way to add special build actions, though the implementation is process execution.

## Control Flow
The header exposes the standard command-function interface used by the CMake interpreter.

## Dependencies
Includes string/vector support and forward declares `cmExecutionStatus`.

## Integration Points
This declaration lets the command table dispatch `exec_program(...)` script calls into the implementation.

## Risks
The comment reflects legacy semantics and can mislead readers about the actual subprocess-oriented implementation, so maintainers need to verify behavior in the source file.

## Test/Build Signals
Build coverage is straightforward. Runtime confidence must come from command-level tests around subprocess execution and variable capture.
