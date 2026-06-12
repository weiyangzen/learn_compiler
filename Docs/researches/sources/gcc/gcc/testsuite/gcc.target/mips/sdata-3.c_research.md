# Research: sources/gcc/gcc/testsuite/gcc.target/mips/sdata-3.c

## Purpose
Targeted MIPS backend test for sdata-3.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `f32a`, `f32b`, `f32c`, `f32d`, `f32e`, `f32f`, `f32g`, `f32h`, `f32i`, `f64a`, `f64b`, `f64c`.
Attributes that shape ABI or codegen: `common`, `nocommon`, `section(".sdata"`.

## Control flow
Top-level flow is split across 18 small function(s): `f32a`, `f32b`, `f32c`, `f32d`, `f32e`, `f32f`, `f32g`, `f32h`, plus 10 more. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-G4 -mexplicit-relocs -mno-extern-sdata`. Source-level attributes steering lowering: `common`, `nocommon`, `section(".sdata"`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression. Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-G4 -mexplicit-relocs -mno-extern-sdata`.
- Post-compile validation uses `assembler` x10; `assembler-not` x8. Representative patterns include `gp_`.
