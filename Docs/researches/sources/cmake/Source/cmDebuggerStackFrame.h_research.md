# Research: sources/cmake/Source/cmDebuggerStackFrame.h

## Purpose
Declares the stack-frame abstraction used by the CMake debugger. It packages one currently executing listfile function with enough metadata for DAP stack and variable queries.

## Important APIs/Data Structures
`cmDebuggerStackFrame` stores a unique id, source filename, `cmListFileFunction` reference, and `cmMakefile*`. Public APIs expose id, file name, line, makefile access, original function metadata, and argument retrieval.

## Control Flow
Frames are created when the adapter observes file-parse or function-call entry and destroyed when execution unwinds. Other debugger subsystems treat them as immutable metadata sources.

## Dependencies
Uses atomics, strings, vectors, and forward declarations for `cmListFileFunction`, `cmListFileArgument`, and `cmMakefile`. The implementation fills in id generation and data access.

## Integration Points
This header is shared by thread, variable-helper, and adapter code. It is the unit of execution context for stack-trace and scope construction.

## Risks
The stored reference to `cmListFileFunction` creates a lifetime contract that is not explicit in the type system. Future richer debugger state may need more than filename, line, and makefile access.

## Test/Build Signals
Compile-time breakage would surface quickly across debugger components. Functional validation is typically indirect through stack and variable protocol tests.
