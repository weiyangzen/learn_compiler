# Research: sources/cmake/Source/cmDebuggerThreadManager.h

## Purpose
Declares the debugger thread manager that hands out logical thread objects and answers stack-trace lookups by id. It is a thin ownership and routing layer.

## Important APIs/Data Structures
Public APIs are `StartThread`, `EndThread`, and `GetThreadStackTraceResponse`. Internal state is the static `NextThreadId` counter and the list of owned thread shared pointers.

## Control Flow
The adapter creates threads through this manager and later tears them down when execution ends. Stack-trace requests are routed through the manager rather than directly to thread objects.

## Dependencies
Uses atomics, lists, shared pointers, and `cm::optional`, with forward declarations for `cmDebuggerThread` and DAP stack-trace types. The implementation provides the lookup logic.

## Integration Points
This header sits between the adapter and thread objects, keeping thread-id allocation centralized. It also serves as the layer that translates DAP thread ids into stored execution contexts.

## Risks
The sparse API reflects the current one-thread debugger model; adding richer thread semantics would likely require redesign. Lack of declared synchronization also implies a caller-side threading contract.

## Test/Build Signals
Compile-time impact is modest because only debugger components include this header. Behavioral testing is straightforward and mostly indirect through adapter protocol tests.
