# Research: sources/gcc/gcc/testsuite/gcc.target/mips/near-far-3.c

## Purpose
Call-lowering test that checks how function-call attributes such as `long_call`, `far`, `short_call`, or `near` affect emitted MIPS call sequences.

## Important APIs/data structures
Top-level functions: `test1`, `test2`, `test3`, `test4`, `test5`.
Attributes that shape ABI or codegen: `far`, `long_call`, `near`, `short_call`.

## Control flow
Top-level flow is split across 5 small function(s): `test1`, `test2`, `test3`, `test4`, `test5`. Most functions are expression-oriented wrappers: they compute one value, return it directly, and exist mainly to give the instruction selector a stable pattern to match.

## Dependencies
Backend configuration is primarily supplied by `-mlong-calls addressing=absolute`. Source-level attributes steering lowering: `far`, `long_call`, `near`, `short_call`. Target-mode helper macros visible in the source: `NOMIPS16`.

## Integration points
This source integrates with the GCC DejaGnu testsuite as a single-file target test under `gcc.target/mips`, so its observable contract is the compiler output rather than any reusable library interface. The main integration point is the post-compilation scanner, which matches emitted assembly or dumps against fixed patterns to confirm backend behavior.

## Risks
Pattern-based assertions are brittle: harmless scheduler, combiner, register-allocation, or assembler pretty-printing changes can break the test without a user-visible regression.

## Test/build signals
- `dg-do`: `compile`.
- `dg-options`: `-mlong-calls addressing=absolute`.
- Post-compile validation uses `assembler` x2; `assembler-not` x3. Representative patterns include `j`.
