# Research: sources/cmake/Source/cmTargetLinkLibrariesCommand.h

## Purpose
Declares the native implementation entry point for `target_link_libraries`.

## Important APIs/Data Structures
Exports `cmTargetLinkLibrariesCommand(args, status)`.

## Control Flow
No local logic; the implementation contains the full parser/state machine.

## Dependencies
Depends on standard headers and a forward declaration of `cmExecutionStatus`.

## Integration Points
Bound into the CMake command table for script execution.

## Risks
Minimal in isolation; local breakage would come from signature mismatch.

## Test/Build Signals
Compile-time registration/linkage is the local build signal.
