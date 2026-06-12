# Research: sources/cmake/Source/cmDebuggerAdapter.cxx

## Purpose
Implements CMake's Debug Adapter Protocol server core. It wires a transport connection to a `cppdap` session, tracks stepping state, mediates breakpoint/exception managers, and synchronizes debugger events with listfile execution callbacks.

## Important APIs/Data Structures
Important classes are the local `SyncEvent` and `Semaphore`, and the main `cmDebuggerAdapter`. Key methods are the constructors, destructor, `ReportExitCode`, `OnFileParsedSuccessfully`, `OnBeginFunctionCall`, `OnEndFunctionCall`, `OnBeginFileParse`, `OnEndFileParse`, `OnMessageOutput`, and `ClearStepRequests`.

## Control Flow
Construction creates the DAP session, registers handlers for initialize/configuration, threads/stack/scopes/variables, pause/continue/step, evaluate, launch, and disconnect, starts listening on the supplied connection, waits for `configurationDone`, and then creates the default debugger thread. During execution, parser callbacks push and pop stack frames, check breakpoints and step conditions, emit `StoppedEvent`s, and block on the continue semaphore until the client resumes execution; shutdown sends exited/terminated events and waits for disconnect.

## Dependencies
Depends on `cppdap`, the custom CMake protocol extensions, breakpoint and exception managers, thread and stack-frame abstractions, `cmMakefile`, `cmListFileCache`, and version metadata. Concurrency uses standard atomics, mutexes, condition variables, and a dedicated session thread.

## Integration Points
This file is the main junction between CMake's interpreter callbacks and external debugger clients. It consumes transport connections from `cmDebuggerConnection` implementations and delegates stack, variable, breakpoint, and exception work to sibling debugger classes.

## Risks
Concurrency and lifetime coordination are the dominant risks: session shutdown, semaphore wakeups, and shared `DefaultThread` access must stay consistent under disconnects and protocol errors. The stepping logic also depends on stack-depth comparisons, so regressions can change user-visible debugger behavior without obvious compile failures.

## Test/Build Signals
Observable protocol events such as `initialized`, `stopped`, `thread`, `exited`, and `terminated` provide strong integration-test hooks. The presence of unit-test-oriented transport helpers and deterministic synchronization objects suggests this file is intended to be exercised by debugger protocol tests rather than only manual use.
