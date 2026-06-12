# Research: sources/cmake/Source/cmDebuggerExceptionManager.h

## Purpose
Declares the debugger component that turns CMake messages into DAP exception stops. It also defines the small data structures used to describe supported exception filters.

## Important APIs/Data Structures
The file defines `cmDebuggerException`, `cmDebuggerExceptionFilter`, and `cmDebuggerExceptionManager`. Public methods are the constructor, `HandleInitializeRequest`, `RaiseExceptionIfAny`, and `ClearAll`; private state includes the current filter enablement map and last exception.

## Control Flow
The manager is instantiated with a DAP session, registers protocol handlers internally, advertises supported filters during initialization, and later evaluates emitted messages against the active filter set.

## Dependencies
Uses `cppdap`, `cm::optional`, `cmMessageType`, and a custom hash functor because some standard libraries do not hash enum classes by default. Synchronization is mutex-based.

## Integration Points
It plugs into the adapter's message-output callback and the custom initialize response type. The header therefore connects protocol capability advertisement to runtime stop behavior.

## Risks
The per-message-type mapping is a maintenance hotspot: new message categories must be added deliberately or they may behave inconsistently. The stored last-exception model also assumes a single-threaded notion of “current exception.”

## Test/Build Signals
Compile-time coverage catches missing includes or message-type mismatches, but protocol-level tests are needed to prove filter defaults and exception-info reporting.
