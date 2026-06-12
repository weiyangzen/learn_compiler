# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/bit_op_cvt.5.c

## Purpose
Instantiates a matrix of macro-generated bit-conversion functions to verify that GCC can optimize bitwise `^` expressions across mixed-width integer casts and return the narrowed value directly for unsigned result types.

## Important APIs/Data Structures
- Macro-style test generators or assertions: `DEF_BIT_CVT_0`.
- Local/standard includes relied on by the test: `"bit_op_cvt.h"`.
- Core data structure is the macro-instantiated type triple `(T1, T2, T3)` that models result type, narrow source type, and widened operand type for each generated function.

## Control Flow
There is no harness in this file. The control flow is entirely in the generated one-block functions from `bit_op_cvt.h`: evaluate the promoted bitwise operation, cast back to the result type, and return. The final scan checks that the optimizer removed redundant temporaries on that path.

## Dependencies
- Source-level include dependencies: `"bit_op_cvt.h"`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates with the `gcc.dg/tree-ssa` harness by compiling macro-generated functions and scanning the `optimized` dump for redundant temporary-return patterns.

## Risks
- The main regression risk is over-aggressive simplification that changes signedness, promotion, or `_Bool` semantics while still making the dump look smaller.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-not "_\[0-9]\+ = \\(u?int\[0-9]\+_t\\) _\[0-9]\+;\\s+return _\[0-9]\+;" "optimized" } }.
