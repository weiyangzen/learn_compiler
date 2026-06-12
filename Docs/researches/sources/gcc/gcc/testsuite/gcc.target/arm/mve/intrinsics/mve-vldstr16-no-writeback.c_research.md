# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/mve-vldstr16-no-writeback.c

## Purpose
This compile-only test uses fn1 as minimal wrappers to pin down MVE code generation, overload resolution, or diagnostics.

## Important APIs/data structures
Important program-facing pieces are named functions: `fn1`.

## Control flow
The file is organized around `fn1`. Its interesting execution paths come from `for` loops, with predicates, vector loads/stores, or scalar helpers arranged so the compiler has one precise lowering case to optimize or diagnose.

## Dependencies
Visible source dependencies are none. Effective-target guards require arm_v8_1m_mve_fp_ok, and compile options/additional options mention arm_v8_1m_mve_fp, -O2.

## Integration points
Within the testsuite, its wrappers are exposed through `fn1`; DejaGnu final checks assert { scan-assembler {vldr\.16\ts[0-9]+, \[r[0-9]+(, #-?[0-9]+)?\]\n} }, { scan-assembler-not {vldr\.16\t[^\n]*\]!} }, { scan-assembler-not {vstr\.16\t[^\n]*\]!} }.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_fp_ok. Final verification uses { scan-assembler {vldr\.16\ts[0-9]+, \[r[0-9]+(, #-?[0-9]+)?\]\n} }, { scan-assembler-not {vldr\.16\t[^\n]*\]!} }, { scan-assembler-not {vstr\.16\t[^\n]*\]!} }. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
