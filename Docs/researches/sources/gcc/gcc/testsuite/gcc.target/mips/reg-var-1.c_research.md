# Research: sources/gcc/gcc/testsuite/gcc.target/mips/reg-var-1.c

## Purpose
Targeted MIPS backend test for reg-var-1.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `__attribute__`, `main`, `test`.
Attributes that shape ABI or codegen: `noinline`.

## Control flow
Top-level flow is split across 3 small function(s): `__attribute__`, `main`, `test`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Source-level attributes steering lowering: `noinline`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. Because the file is marked for execution, it also integrates with the target runtime environment: the generated program must run successfully, not just compile.

## Risks
Execution- or volatility-sensitive tests rely on precise lowering; aggressive optimization or ABI changes can alter the observable pattern even when semantics stay correct.

## Test/build signals
- `dg-do`: `run`.
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
