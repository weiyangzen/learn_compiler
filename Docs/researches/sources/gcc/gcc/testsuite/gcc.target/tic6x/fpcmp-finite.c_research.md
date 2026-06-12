# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/fpcmp-finite.c

## Purpose
This TIC6x test covers ABI, instruction selection, library-call avoidance, weak/long-call lowering, or floating-point codegen details specific to the TI C6x backend.

## Important APIs/Data Structures
Functions under test: `gedf`, `ledf`, `gesf`, `lesf`. State carriers/global data: `return x >= y;`, `return x <= y;`, `return x >= y;`, `return x <= y;`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Effective-target requirements: `ti_c67x`. Key compiler options: `-O2 -ffinite-math-only`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
Assembly must not contain `cmpeq`. Primary build flags: `-O2 -ffinite-math-only`. Target gating: `ti_c67x`.
