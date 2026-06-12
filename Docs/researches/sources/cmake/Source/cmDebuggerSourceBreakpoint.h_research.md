# Research: sources/cmake/Source/cmDebuggerSourceBreakpoint.h

## Purpose
Declares the small data holder used for debugger source breakpoints. It stores identity, current line, and validity state.

## Important APIs/Data Structures
`cmDebuggerSourceBreakpoint` exposes `GetId`, `GetLine`, `ChangeLine`, `GetIsValid`, and `Invalid`. Stored fields are `Id`, `Line`, and `IsValid`.

## Control Flow
The object is created with an id and line, may later have its line recalibrated, and can be marked invalid if the manager cannot bind it to executable source.

## Dependencies
Uses only fixed-width integers and CMake configuration headers. It is deliberately decoupled from DAP protocol types.

## Integration Points
Breakpoint management code stores these objects in per-file vectors and converts them to DAP breakpoint responses/events when needed. The header keeps that state representation simple.

## Risks
The class cannot express richer breakpoint semantics such as conditions or log points. Its mutability also assumes single-owner coordination by the breakpoint manager.

## Test/Build Signals
Most verification happens indirectly through breakpoint manager tests. The straightforward inline API makes compile-time misuse easy to catch.
