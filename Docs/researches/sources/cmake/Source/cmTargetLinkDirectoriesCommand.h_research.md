# Research: sources/cmake/Source/cmTargetLinkDirectoriesCommand.h

## Purpose
Declares the command entry point for `target_link_directories`.

## Important APIs/Data Structures
Exports `cmTargetLinkDirectoriesCommand(args, status)`.

## Control Flow
The header is declarative only; the `.cxx` implementation performs parsing and target mutation.

## Dependencies
Depends on standard string/vector headers and forward declaration of `cmExecutionStatus`.

## Integration Points
Used by the native command dispatch layer.

## Risks
Low; only function-signature mismatch would cause local failures.

## Test/Build Signals
Compile-time linkage is the main signal.
