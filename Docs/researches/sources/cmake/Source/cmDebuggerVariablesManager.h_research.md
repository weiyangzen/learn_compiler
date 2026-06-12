# Research: sources/cmake/Source/cmDebuggerVariablesManager.h

## Purpose
Declares the callback registry used to answer debugger variable expansion requests. It is a small indirection layer keyed by variables-reference id.

## Important APIs/Data Structures
`cmDebuggerVariablesManager` exposes `HandleVariablesRequest` publicly and keeps `RegisterHandler`/`UnregisterHandler` private to its friend `cmDebuggerVariables`. The stored data structure is an `unordered_map` from `int64_t` ids to handler functions returning `dap::Variable` arrays.

## Control Flow
Variable nodes self-register into this manager, and thread-level DAP handlers query it when a client expands a variable collection. The manager itself does no caching beyond the raw handler map.

## Dependencies
Uses `cppdap` protocol/types, function objects, and unordered maps. The declaration is intentionally lightweight and debugger-specific.

## Integration Points
This header connects the generic variable-node class to thread-level request handling. It is central to the DAP `variablesReference` mechanism used throughout the debugger.

## Risks
The friend-based registration model keeps the public API narrow but couples the manager strongly to `cmDebuggerVariables`. Lack of declared synchronization also implies a non-obvious threading contract.

## Test/Build Signals
Compile-time validation is straightforward. Runtime behavior is best checked through unit tests around handler lifecycle and through debugger integration tests for nested variable expansion.
