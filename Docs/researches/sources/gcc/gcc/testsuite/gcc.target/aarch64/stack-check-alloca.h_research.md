# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/stack-check-alloca.h

## Purpose
This header is shared test scaffolding for the AArch64 stack-check subset. It parameterizes the stack object size through macros and provides the small helper functions that the including tests compile under different stack-clash settings.

## Important APIs/Data Structures
- Named functions in this file: `g`, `f_caller`.

## Control Flow
Control flow is otherwise straight-line across 2 local function definition(s). The interesting behavior comes from data layout, calling convention, or instruction selection rather than branching.

## Dependencies
- - The file depends primarily on the AArch64 target backend and the DejaGNU testsuite harness.

## Integration Points
the header integrates only through includers in this subset, so its contract is indirect and macro-driven.

## Risks
- Because this file is header-only scaffolding, its behavior is not self-contained; mis-set includer macros can change the generated frame shape completely.

## Test/Build Signals
- Mode: no direct `dg-do` directive in this file; it is consumed or parameterized by other tests.
- Final verification: no `dg-final` clauses in this file; the main signal is whether compilation or execution succeeds under the requested options.
