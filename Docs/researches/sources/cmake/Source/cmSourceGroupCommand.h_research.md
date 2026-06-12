# Research: sources/cmake/Source/cmSourceGroupCommand.h

## Purpose
Declares the `source_group()` command handler.

## Important APIs/data structures
Exports one free function, `cmSourceGroupCommand`.

## Control flow
The header is declarative only and follows the common command-entry signature used throughout CMake.

## Dependencies
Uses standard string/vector headers and a forward declaration of `cmExecutionStatus`.

## Integration points
Pairs with the implementation that fills `cmSourceGroup` structures from user command input.

## Risks
No interface-specific complexity appears here; the real compatibility surface is in the command parser and tree-building implementation.

## Test/build signals
No local cues beyond the conventional interpreter-command declaration.
