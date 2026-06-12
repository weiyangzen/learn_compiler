# Research: sources/gcc/gcc/testsuite/c-c++-common/guality/Og-dce-2.c

## Purpose
This `guality` test is a debug-info quality regression for `Og-dce-2.c`. It builds or runs a minimal program under `-Og`-style settings and relies on debugger-directed `dg-final` probes to check that optimized code still exposes expected source-level state.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `main`.
- User-defined types and data shapes: `struct s`.
- Global state/declarations that carry the test condition: `struct s x`.

## Control Flow
The file is organized around `main`, which contains the entire test scenario. The test uses 2 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-g`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- `dg-final { gdb-test ... }` probes make debugger state part of the contract, so this file integrates with both the compiler and the testsuite debugger harness.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `run`.
- Pinned build flags: `-g`.
- Debugger-based postchecks are present, so debug info quality is part of the build signal.
