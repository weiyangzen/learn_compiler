# Research: sources/cmake/Source/cmDebuggerVariables.h

## Purpose
Declares the generic debugger variable-node abstraction and the small typed value wrapper used to build variable lists. It is the core data model for DAP `variablesReference` trees in the CMake debugger.

## Important APIs/Data Structures
`cmDebuggerVariableEntry` is a convenience value wrapper with constructors for strings, booleans, and integers. `cmDebuggerVariables` exposes ids, name/value access, `AddSubVariables`, sorting and empty-string controls, and an overridable `HandleVariablesRequest`; important private state includes the callback for leaf enumeration and the child-node vector.

## Control Flow
Nodes are created with or without a key/value callback, registered with a variables manager, and later expanded on demand when a DAP client asks for their children. Subclasses or helper-created instances can override request handling for specialized behavior.

## Dependencies
Uses atomics, function objects, shared pointers, vectors, and `cppdap` variable types. The manager type is forward-declared to keep ownership decoupled.

## Integration Points
This header is used throughout the debugger stack, especially by the variables helper and thread classes. It provides the common protocol-facing structure for exposing internal CMake state.

## Risks
Because nodes own child nodes and self-register handlers, ownership mistakes can lead to dangling DAP references. The default assumption that leaf values are strings unless otherwise specified may also flatten richer internal types.

## Test/Build Signals
The declaration shape is central to debugger variable handling, so compile-time changes have wide impact. Functional validation should cover id stability, sorting, and child expansion behavior.
