# Research: sources/cmake/Source/cmDebuggerThread.h

## Purpose
Declares the debugger's logical thread object. It models a call stack plus frame-scoped variables and exposes the protocol-facing queries built on top of that state.

## Important APIs/Data Structures
Public APIs include frame push/pop and lookup, stack-size reporting, `GetScopesResponse`, and `GetVariablesResponse`. Internal maps index frames by id and cache `dap::Scope` lists and `cmDebuggerVariables` trees per frame.

## Control Flow
The adapter mutates the thread in response to interpreter events, while DAP handlers query it for stack, scope, and variable data. A friend free function builds `StackTraceResponse` objects from the stored frame list.

## Dependencies
Uses mutexes, unordered maps, shared pointers, and `cppdap` protocol types. It forward-declares the stack-frame and variables classes to keep the header relatively small.

## Integration Points
This class is owned by `cmDebuggerThreadManager` and called by `cmDebuggerAdapter`. It is the immediate source of truth for most execution-state queries exposed to the debugger client.

## Risks
The interface assumes variable trees are frame-local and cached indefinitely until frame pop. If future debugger support adds multiple concurrent threads or async evaluation, the current data layout will likely need expansion.

## Test/Build Signals
Compilation covers most API compatibility. Functional correctness is observable via `stackTrace`, `scopes`, and `variables` DAP tests.
