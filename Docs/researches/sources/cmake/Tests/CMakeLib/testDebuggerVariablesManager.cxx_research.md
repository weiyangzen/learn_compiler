# Research: sources/cmake/Tests/CMakeLib/testDebuggerVariablesManager.cxx

## Purpose
Checks registration and lifetime behavior in `cmDebuggerVariablesManager`.

## Important APIs/Data Structures
- `cmDebuggerVariablesManager`.
- `cmDebuggerVariables`.
- DAP `VariablesRequest`.
- Single test function `testVariablesRegistration()`.

## Control Flow
- Creates a variables manager and registers one local variable collection backed by a lambda.
- Issues a `VariablesRequest` using the collection’s ID and verifies one variable is returned.
- Resets the shared pointer, issues the same request again, and confirms the manager no longer returns the released variable set.
- Aggregates the result via `runTests()`.

## Dependencies
- Includes debugger variable headers, cppdap protocol/types, and `testCommon.h`.

## Integration Points
- Defines the manager’s weak-lifetime semantics for debugger variable collections, which matters when stack frames or scopes disappear.

## Risks
- Lifetime-based behavior can be subtle; if the manager’s ownership model changes, this test will need coordinated updates with all debugger-variable producers.

## Test/Build Signals
- Debugger-enabled aggregated test with one focused ownership regression.
