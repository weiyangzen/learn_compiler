# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/vect-early-break-cbranch.c

## Purpose
This file is a GCC testsuite `compile` case covering vectorization of loops with early-break conditions and predicate-controlled branch exits under `gcc.target/aarch64/sve`.
It is primarily an assembly-shape regression ensuring that vectorized early-exit loops branch on predicate emptiness after the comparison.

## Important APIs/data structures
Primary functions/macros under test: f1, f2, f3, f4, f5, f6.
Macro layer: N.
The notable state is the pair of global arrays `a` and `b`; the loop consumes `a` both as data and as the early-break condition source.

## Control flow
The file is compile-oriented. Its executable control flow comes from generated kernels with 6 `for` loops and 6 explicit `if` conditions after macro expansion.
Each loop updates `b[i]`, evaluates a comparison on `a[i]`, and may break immediately; the regression is about preserving this short-circuit exit while still vectorizing prefix iterations.

## Dependencies
Toolchain configuration is driven by DejaGnu options such as: -O3 -fno-schedule-insns -fno-reorder-blocks -fno-schedule-insns2.
DejaGnu execution mode markers: compile.

## Integration points
The file integrates with the GCC DejaGnu testsuite by encoding expectations in `dg-*` directives and final assembler/body scans.
These regressions cover the integration between loop vectorization, loop epilog/exit generation, and backend predicate-to-branch lowering.

## Risks
The main regression risk is backend instruction selection drift: different predicates, extra setup instructions, or fallback scalarization can satisfy compilation while violating the intended code shape.
Early-break vectorization is high-risk because it combines data updates and control-flow exit conditions; mistakes can overrun past the first triggering element or under-update prefixes.

## Test/build signals
Declared DejaGnu mode: compile.
Key options: -O3 -fno-schedule-insns -fno-reorder-blocks -fno-schedule-insns2.
Build validation is primarily structural, using 1 function-body pattern check(s).
