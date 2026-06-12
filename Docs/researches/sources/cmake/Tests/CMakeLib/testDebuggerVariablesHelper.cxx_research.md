# Research: sources/cmake/Tests/CMakeLib/testDebuggerVariablesHelper.cxx

## Purpose
Broad construction test for `cmDebuggerVariablesHelper`, ensuring many internal CMake structures can be projected into debugger variable trees.

## Important APIs/Data Structures
- `CreateVariablesRequest(int64_t)`.
- `Dummies` bundle and `CreateDummies(...)` helper that instantiate `cmake`, `cmState`, `cmGlobalGenerator`, and `cmMakefile` scaffolding.
- Test functions covering policy maps, pair vectors, sets, string vectors, targets, global generators, tests, makefiles, stack frames, backtrace string vectors, file sets, and file-set collections.

## Control Flow
- Creates minimal in-memory CMake state objects needed to synthesize production structures.
- For each supported source type, calls `cmDebuggerVariablesHelper::Create(...)`, then issues variable requests and compares the resulting DAP variable trees against expectations using helper macros.
- Aggregates the many construction scenarios through `testDebuggerVariablesHelper()`.

## Dependencies
- Includes debugger variable/helper headers plus many core CMake model types: `cmMakefile`, `cmTarget`, `cmPolicies`, `cmFileSet`, `cmTest`, `cmState`, `cmGlobalGenerator`, and others.
- Uses `testCommon.h` and `testDebugger.h`.

## Integration Points
- This file is the main bridge between internal CMake object graphs and debugger variable presentation.
- Its breadth shows that the debugger is expected to inspect a wide range of domain objects, not only simple scalars.

## Risks
- High coupling to many internal types means refactors in unrelated subsystems can require debugger-variable fixture updates.
- Because it synthesizes partial CMake state, failures can come from either debugger projection logic or object-setup assumptions.

## Test/Build Signals
- One of the largest debugger tests in the listed set.
- Debugger-enabled aggregated test with many source-type-specific sections.
