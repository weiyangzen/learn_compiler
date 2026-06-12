# Research: sources/cmake/Source/cmDebuggerExceptionManager.cxx

## Purpose
Implements debugger-side exception filtering for CMake message events. It lets the DAP client choose which message categories should pause execution and exposes exception details on demand.

## Important APIs/Data Structures
Important APIs are the constructor, `HandleInitializeRequest`, `RaiseExceptionIfAny`, and `ClearAll`; internal request handlers cover `setExceptionBreakpoints` and `exceptionInfo`. State consists of `RaiseExceptions`, `ExceptionMap`, and the optional cached `TheException` payload.

## Control Flow
Construction registers the two DAP handlers and seeds the mapping from `MessageType` values to user-facing exception filters, enabling fatal/internal errors by default. `RaiseExceptionIfAny` checks the active filter set for each message, caches details for later `exceptionInfo`, and returns a `StoppedEvent` when execution should pause.

## Dependencies
Depends on `cppdap`, `cmMessageType`, and the custom initialize-response protocol extension. A mutex protects mutable filter and last-exception state.

## Integration Points
`cmDebuggerAdapter::OnMessageOutput` calls `RaiseExceptionIfAny` whenever CMake emits a message. The manager also mutates the initialize response so clients learn which exception filters are supported.

## Risks
The filter model is intentionally simple and keyed by message category only, so it cannot express richer exception policies. Clearing all filters on disconnect or error is correct for teardown but would lose state if the adapter ever supported session restart.

## Test/Build Signals
Protocol tests can assert default filters, `setExceptionBreakpoints` behavior, and the one-shot `exceptionInfo` response semantics. Since message categories are mapped explicitly, adding new `MessageType` values requires updating tests and this implementation together.
