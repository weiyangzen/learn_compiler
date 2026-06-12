# Research: sources/cmake/Source/cmTargetSourcesCommand.h

## Purpose
Declares the command entry point for `target_sources`.

## Important APIs/Data Structures
Exports `cmTargetSourcesCommand(args, status)`.

## Control Flow
No local logic; implementation handles both ordinary source entries and file-set parsing.

## Dependencies
Depends on standard containers and forward declaration of `cmExecutionStatus`.

## Integration Points
Used by command registration and invocation infrastructure.

## Risks
Low in isolation; only signature consistency matters.

## Test/Build Signals
Compile-time linkage is the primary local signal.
