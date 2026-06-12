# Research: sources/cmake/Source/cmDebuggerThread.cxx

## Purpose
Implements the debugger's per-thread execution model, even though current CMake debugging uses a single logical thread. It owns stack frames, lazily created scopes, and variable trees for each frame.

## Important APIs/Data Structures
Key methods are the constructor, `PushStackFrame`, `PopStackFrame`, `GetTopStackFrame`, `GetStackFrame`, `GetScopesResponse`, `GetVariablesResponse`, and the free `GetStackTraceResponse`. Important state includes `Frames`, `FrameMap`, cached `FrameScopes`, cached `FrameVariables`, and a shared `cmDebuggerVariablesManager`.

## Control Flow
Frames are pushed and popped under a mutex as the adapter reports interpreter entry and exit. Scope requests lazily create a `Locals` variable tree through `cmDebuggerVariablesHelper`, cache the resulting scope/variables per frame id, and variable requests then dispatch through the variables manager; stack-trace requests iterate frames from newest to oldest and format the name according to optional DAP formatting flags.

## Dependencies
Depends on `cppdap`, stack-frame and variable helper classes, `cmListFileCache`, and string helpers. The implementation is thread-safe at the object level via an internal mutex.

## Integration Points
`cmDebuggerAdapter` uses this class as the main execution-context store behind `threads`, `stackTrace`, `scopes`, and `variables` requests. The variables helper and manager are tightly coupled collaborators.

## Risks
Cached scopes and variables must be invalidated when frames are popped, and stale ids would confuse clients if that logic drifts. The stack-trace formatter also exposes listfile arguments directly, so formatting changes are user-visible protocol changes.

## Test/Build Signals
DAP request/response tests can validate stack ordering, formatted frame names, scope caching, and variable-tree ids. The single-thread current use still benefits from thread-safe code because session handlers and execution callbacks can race.
