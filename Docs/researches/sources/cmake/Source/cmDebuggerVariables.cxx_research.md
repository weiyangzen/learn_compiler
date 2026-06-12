# Research: sources/cmake/Source/cmDebuggerVariables.cxx

## Purpose
Implements the generic variable-tree node used by the CMake debugger. It supports both key/value leaf enumeration and nested sub-variable collections while registering itself with a variables manager for DAP lookup.

## Important APIs/Data Structures
Important pieces are the static atomic `NextId`, both constructors, `AddSubVariables`, `HandleVariablesRequest`, `EnumerateSubVariablesIfAny`, `ClearSubVariables`, and the destructor. Local constants define DAP presentation hints for private data and collection nodes.

## Control Flow
Construction allocates a unique variables-reference id and registers a handler with `cmDebuggerVariablesManager`. On a variables request, the node materializes key/value entries from an optional callback, filters empty strings if requested, appends nested collection children as references, sorts by name unless disabled, and returns the final `dap::Variable` array; destruction unregisters the handler and drops child references.

## Dependencies
Depends on `cppdap` types, `cmDebuggerVariablesManager`, and standard algorithms. The node itself is transport-agnostic except for emitting DAP variable structures.

## Integration Points
`cmDebuggerThread` and `cmDebuggerVariablesHelper` build trees of these objects to represent locals, cache entries, targets, tests, and other state snapshots. The variables manager turns the stored ids back into DAP responses.

## Risks
Lifetime is tightly coupled to manager registration: stale ids or leaked nodes would break the DAP variables tree. Callback-based value materialization is flexible but can capture large objects or references incorrectly if helper code is careless.

## Test/Build Signals
Deterministic sorting, id registration, and child-variable references provide good unit-test hooks. End-to-end debugger tests can additionally validate how these nodes appear in `variables` responses.
