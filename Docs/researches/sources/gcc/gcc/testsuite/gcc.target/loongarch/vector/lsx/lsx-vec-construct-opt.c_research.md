# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vec-construct-opt.c

## Purpose
This compile-only optimization test checks whether GCC recognizes specific vector constructor patterns and lowers them to efficient LSX instructions instead of scalar insert sequences. It is about construction quality, not numerical execution.

## Important APIs/Data Structures
- Uses LSX vector typedefs from `lsxintrin.h`: `v2i64`, `v4i32`, `v8i16`, `v16i8`, `v2f64`, and `v4f32`.
- Global pointer declarations like `x_di`, `x_si`, `x_hi`, `x_qi`, `y_df`, and `y_sf` provide memory-fed constructor inputs.
- The generated functions build vectors with literal initializer syntax rather than calling intrinsics directly.

## Control Flow
- Each function returns one constructed vector value derived from a small number of scalar loads.
- There is no runtime harness; `dg-final` directives scan the final assembly for optimized LSX idioms.
- The directives specifically look for `vldrepl.d`, `vshuf4i.w`, `vreplvei.d`, and `vilvl.{d,w}`, and one case explicitly bans `vextrins.d`.

## Dependencies
- Includes `lsxintrin.h`.
- Uses `dg-do compile` and `dg-options "-mlsx -O3"` to encourage aggressive optimization.

## Integration Points
- Exercises GCC's constructor simplification and LoongArch backend pattern selection.
- Helps ensure vector constant/load formation prefers compact LSX instructions over repeated scalar `vinsgr2vr`-style assembly sequences.

## Risks
- These tests are intentionally sensitive to exact opcode choice, so backend improvements that emit equivalent but different code may require expectation updates.
- Function names are baked into regex-based scan patterns, coupling test behavior to symbol naming.

## Test/Build Signals
- Build signal is successful optimized compilation with LSX enabled.
- The main verification comes from `scan-assembler-times` and `scan-assembler-not`.
- This file is one of the stronger code-shape tests in the set because it checks both positive and negative opcode expectations.
