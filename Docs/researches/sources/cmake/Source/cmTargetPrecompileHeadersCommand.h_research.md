# Research: sources/cmake/Source/cmTargetPrecompileHeadersCommand.h

## Purpose
Declares the native command entry point for `target_precompile_headers`.

## Important APIs/Data Structures
Exports `cmTargetPrecompileHeadersCommand(args, status)`.

## Control Flow
No logic here; implementation uses the shared target-property command framework.

## Dependencies
Depends on standard headers and a forward declaration of `cmExecutionStatus`.

## Integration Points
Included by command dispatch code.

## Risks
Minimal outside signature compatibility.

## Test/Build Signals
Compile-time linkage is the immediate local signal.
