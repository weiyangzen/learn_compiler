# Research: sources/gcc/gcc/testsuite/gcc.target/arm/mve/intrinsics/uqrshll_sat64.c

## Purpose
This compile-only test validates that GCC accepts and lowers uqrshll_reg, uqrshll to the intended MVE instruction sequence.

## Important APIs/data structures
Important program-facing pieces are intrinsic calls: `uqrshll_reg`, `uqrshll`; named functions: `uqrshll_reg`.

## Control flow
The file is mostly declarative, centered on `uqrshll_reg`. There is little dynamic control flow in source form; the important path is the compiler's parsing, overload selection, and final assembly/diagnostic checks.

## Dependencies
Visible source dependencies are "arm_mve.h". Effective-target guards require arm_v8_1m_mve_ok, and compile options/additional options mention arm_v8_1m_mve, -O2.

## Integration points
Within the testsuite, the file includes sibling test code such as `arm_mve.h`; it exercises ACLE entry points like `uqrshll_reg`, `uqrshll`; DejaGnu final checks assert { scan-assembler "uqrshll\\tr\[0-9\]+, r\[0-9\]+, #64, r\[0-9\]+" }.

## Risks
Key risks are that assembler regexes are brittle against harmless instruction scheduling, register allocation, or spelling changes.

## Test/build signals
The primary DejaGnu mode is `compile`. Guards mention arm_v8_1m_mve_ok. Final verification uses { scan-assembler "uqrshll\\tr\[0-9\]+, r\[0-9\]+, #64, r\[0-9\]+" }. Expected diagnostics count: 0 `dg-error` and 0 `dg-message` markers. Expected program output markers mention none.
