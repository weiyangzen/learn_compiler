# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/sqrt-1.c

## Purpose
This compile-only test validates vectorized square-root lowering for `_Float16`, `float`, and `double` fixed-length vectors. It instantiates 30 total cases and checks both the final RVV instruction choice and the optimized GIMPLE shape.

## Important APIs/Data Structures
- `DEF_OP_V(sqrt, n, type, builtin)` is the generator; it is used with `__builtin_sqrtf16`, `__builtin_sqrtf`, and `__builtin_sqrt`.
- Coverage is 11 half-precision widths (2..2048), 10 single-precision widths (2..1024), and 9 double-precision widths (2..512).
- DejaGnu checks require `vfsqrt.v` 30 times, forbid `csrr`, and inspect the `optimized` tree dump for unwanted tuple-like remnants such as `1,1` or `1024,1024`.

## Control Flow
The file is macro-declarative. Each generated function likely applies a lane-wise sqrt builtin to a fixed-length vector, and the testsuite validates both optimized IR shape and final assembly.

## Dependencies
It depends on `def.h`, RVV plus ZVFH support, `-ffast-math`, and `-fdump-tree-optimized`. The dump flag is essential because part of the test contract lives at the tree-optimization stage.

## Integration Points
This test spans multiple GCC phases: builtin vectorization/optimization, RVV instruction selection, and DejaGnu dump scanning. It is broader than the pure assembler-shape tests because it also constrains the optimized IR.

## Risks
The tree-dump string checks are fragile against harmless formatting or optimization-pipeline changes. The helper macro body is uninspected, so exact source-level expression structure is inferred from the builtin names and scan expectations.

## Test/Build Signals
Success requires exactly 30 `vfsqrt.v` instructions, no `csrr`, and absence of all listed tuple strings in the optimized dump. Together those signals imply clean vector lowering rather than scalarized or constructor-heavy fallback.
