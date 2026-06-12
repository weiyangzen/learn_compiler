# Research: sources/cmake/Source/cmDebuggerBreakpointManager.h

## Purpose
Declares the breakpoint manager used by the CMake debugger. It owns source breakpoint tables and the parsed function-location data needed to validate them.

## Important APIs/Data Structures
Key structures are `cmDebuggerFunctionLocation` and `cmDebuggerBreakpointManager`. Public methods are the constructor, `SourceFileLoaded`, `GetBreakpoints`, `GetBreakpointCount`, and `ClearAll`; internal maps track breakpoints, known function ranges, and files awaiting validation.

## Control Flow
The class is created with a `dap::Session*` and registers its own request handler. Callers then feed it parsed source metadata and query it for hit breakpoint ids during execution.

## Dependencies
Uses mutexes, unordered maps/sets, `cppdap` protocol types, and `cmDebuggerSourceBreakpoint`. The implementation supplies normalization and calibration behavior.

## Integration Points
This header is consumed by `cmDebuggerAdapter`, which delegates both DAP breakpoint requests and runtime breakpoint-hit checks to the manager. It also depends conceptually on listfile parsing output.

## Risks
The data model assumes a path-keyed, per-file breakpoint namespace and function-entry execution model. Any future debugger support for finer-grained stepping or conditional breakpoints would require expanding this interface.

## Test/Build Signals
Header changes will affect the adapter immediately at compile time. Runtime behavior is best validated through DAP tests that assert verification and hit ids.
