# Research: sources/gcc/gcc/testsuite/gcc.target/mips/tls-1.c

## Purpose
Targeted MIPS backend test for tls-1.c, using a small source snippet to verify instruction selection, ABI behavior, or a previously reported regression.

## Important APIs/data structures
Top-level functions: `foo`.
Attributes that shape ABI or codegen: `tls_model ("initial-exec"`.

## Control flow
Top-level flow is split across 1 small function(s): `foo`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-mgp32`. Source-level attributes steering lowering: `tls_model ("initial-exec"`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface.

## Risks
The main risk is backend drift: instruction selection may change in shape while still being correct, forcing the test to be updated alongside the implementation.

## Test/build signals
- `dg-do`: implicit compile-only behavior.
- `dg-options`: `-mgp32`.
- No explicit post-compilation scan is present; success comes from compiling cleanly or from matching expected diagnostics.
