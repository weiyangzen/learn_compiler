# Research: sources/cmake/Tests/CMakeLib/testDebuggerVariables.cxx

## Purpose
Validates `cmDebuggerVariables` object identity, construction behavior, filtering of empty entries, output ordering, and optional variable-type support in DAP responses.

## Important APIs/Data Structures
- `CreateVariablesRequest(int64_t)`.
- Test functions `testUniqueIds`, `testConstructors`, `testIgnoreEmptyStringEntries`, `testSortTheResult`, `testNoSupportsVariableType`.
- `cmDebuggerVariables` and `cmDebuggerVariablesManager`.
- DAP `VariablesRequest`/`Variable` types.

## Control Flow
- Builds debugger-variable collections with different lazy content providers.
- Checks that IDs are unique and that constructed variable nodes expose expected names/values/references.
- Verifies empty-string entries are omitted, results are sorted deterministically, and type metadata is absent when unsupported.
- Aggregates all checks in `testDebuggerVariables()`.

## Dependencies
- Includes debugger variable headers, cppdap protocol/types, `testCommon.h`, and `testDebugger.h`.

## Integration Points
- Covers the DAP-facing representation of debugger variables, which feeds IDE variable views during CMake debugging.

## Risks
- Deterministic sorting expectations can break if variable ordering policy changes.
- Lazy provider callbacks mean lifetime and manager registration behavior are part of the contract, not just value rendering.

## Test/Build Signals
- Debugger-enabled aggregated test with multiple focused sections around variable-tree semantics.
