# Research: sources/cmake/Source/cmIfCommand.h

## Purpose
Declares the entry point for the `if()` listfile command implementation.

## Important APIs/Data Structures
- `bool cmIfCommand(std::vector<cmListFileArgument> const& args, cmExecutionStatus& status);`
- Forward declarations keep the interface narrow: the command only promises to consume parsed listfile arguments and mutate execution status.

## Control Flow
The header exposes `cmIfCommand` as the command handler registered elsewhere in CMake’s command table. Actual branch replay and condition handling live in the `.cxx`.

## Dependencies
Requires only `std::vector`, `cmExecutionStatus`, and `cmListFileArgument` declarations at interface level.

## Integration Points
Used by command registration and dispatch layers that invoke listfile command handlers with raw parsed arguments.

## Risks
Because the signature uses low-level parsed arguments rather than already-expanded strings, callers must preserve correct listfile argument semantics. Any signature change ripples through command registration.

## Test/Build Signals
Build signal is minimal and stable. Functional signal comes entirely from `if()/elseif()/else()/endif()` language tests that drive the implementation behind this declaration.
