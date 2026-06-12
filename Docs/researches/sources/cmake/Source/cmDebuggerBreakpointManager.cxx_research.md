# Research: sources/cmake/Source/cmDebuggerBreakpointManager.cxx

## Purpose
Implements source breakpoint storage, validation, and line calibration for the CMake debugger. It translates client breakpoint requests into executable function-entry breakpoints tied to parsed listfile structure.

## Important APIs/Data Structures
Important APIs are the constructor, `SourceFileLoaded`, `GetBreakpoints`, `GetBreakpointCount`, and `ClearAll`; private helpers are `HandleSetBreakpointsRequest`, `FindFunctionStartLine`, and `CalibrateBreakpointLine`. Core state is held in maps from normalized source path to breakpoint lists and known function line ranges.

## Control Flow
The DAP `setBreakpoints` handler replaces any existing breakpoints for a file, normalizes the path, and either validates each requested line immediately against known function ranges or stores it as pending until the file loads. When `SourceFileLoaded` arrives, the manager records function spans, recalibrates pending breakpoints to the nearest valid function start, and emits `BreakpointEvent` updates back to the client.

## Dependencies
Depends on `cppdap`, `cmSystemTools` for path normalization, and `cmListFileFunction` metadata from parsed listfiles. Synchronization is done with a mutex because requests and execution callbacks may arrive from different threads.

## Integration Points
The adapter asks this manager for breakpoint hits during `OnBeginFunctionCall`, and parser notifications call `SourceFileLoaded` after a file is parsed successfully. The manager therefore bridges static source locations from the client to dynamic function-call events in the interpreter.

## Risks
Breakpoint semantics are coarse because execution stops only at function starts, so line calibration behavior is critical and potentially surprising to users. Path normalization also matters on case-insensitive filesystems; mistakes there would make breakpoints appear to vanish or never bind.

## Test/Build Signals
The emitted `BreakpointEvent` updates and verified/unverified line results are strong observable signals for protocol tests. The pending-validation path is particularly worth exercising because it covers breakpoints set before a listfile is parsed.
