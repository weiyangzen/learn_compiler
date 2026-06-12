# Research: sources/cmake/Source/cmDebuggerAdapter.h

## Purpose
Declares the debugger adapter and the abstract transport interface it uses. It defines the entry points that let the CMake interpreter notify the debugger about parse and execution events.

## Important APIs/Data Structures
`cmDebuggerConnection` abstracts `StartListening`, `WaitForConnection`, and DAP reader/writer access. `cmDebuggerAdapter` exposes constructors, `ReportExitCode`, parse/function callbacks, and `OnMessageOutput`; private state includes session/thread synchronization, stepping flags, thread management, breakpoint/exception managers, and variable-type capability tracking.

## Control Flow
The adapter is created around a transport, started internally during construction, then fed interpreter callbacks as CMake parses and executes listfiles. Cleanup is RAII-based via the destructor and explicit exit reporting.

## Dependencies
Uses atomics, threads, mutexes, `cppdap` IO interfaces, and forward declarations for listfile functions, makefiles, and debugger helpers. The implementation fills in the protocol handling and synchronization details.

## Integration Points
This header is consumed by the interpreter side of CMake that wants debugger support and by platform-specific transport implementations such as the POSIX pipe connection. It is the primary contract for debugger enablement inside the source tree.

## Risks
The constructor-centric startup model means failures during transport setup throw before the object is fully usable. The large amount of private mutable state also indicates strong coupling to sibling debugger classes.

## Test/Build Signals
Compile-time API stability matters because transports and interpreter hooks both depend on this declaration. Functional behavior is mainly validated through end-to-end debugger protocol tests.
