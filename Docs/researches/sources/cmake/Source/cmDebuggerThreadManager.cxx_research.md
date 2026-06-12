# Research: sources/cmake/Source/cmDebuggerThreadManager.cxx

## Purpose
Implements the small manager that owns debugger thread objects and routes stack-trace requests by thread id. It provides id allocation and lifetime tracking for logical debugger threads.

## Important APIs/Data Structures
Key methods are `StartThread`, `EndThread`, and `GetThreadStackTraceResponse`. The manager stores a `std::list<std::shared_ptr<cmDebuggerThread>>` and a static atomic `NextThreadId`.

## Control Flow
`StartThread` allocates a new id, creates a thread object, stores it, and returns it. `GetThreadStackTraceResponse` linearly finds the requested thread id and delegates to `GetStackTraceResponse`; `EndThread` removes a thread from the owned list.

## Dependencies
Depends on `cmDebuggerThread`, `cppdap` stack-trace types, and `cm::optional`. The logic is intentionally simple because current debugger usage involves very few threads.

## Integration Points
`cmDebuggerAdapter` uses the manager to create the default CMake script thread at startup, answer `threads` and `stackTrace` requests, and emit thread-exit events on shutdown.

## Risks
Lookup is linear in the thread count, which is acceptable today but would not scale to many concurrent threads. There is also no internal locking, so callers must coordinate access if thread creation and queries ever become concurrent.

## Test/Build Signals
Behavior is easy to cover with unit-style tests around id generation and missing-thread lookups. Integration tests mainly see its effects through the adapter's DAP responses.
