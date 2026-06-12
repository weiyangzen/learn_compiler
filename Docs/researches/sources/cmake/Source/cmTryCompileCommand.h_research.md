# Research: sources/cmake/Source/cmTryCompileCommand.h

## Purpose
Declares the command entry point for `try_compile`.

## Important APIs/Data Structures
Exports `cmTryCompileCommand(args, status)`.

## Control Flow
No logic in the header; the implementation validates the command and delegates to `cmCoreTryCompile`.

## Dependencies
Depends on standard containers and forward declaration of `cmExecutionStatus`.

## Integration Points
Used by command registration infrastructure.

## Risks
Only signature drift matters locally.

## Test/Build Signals
Compile-time registration/linkage is the immediate signal.
