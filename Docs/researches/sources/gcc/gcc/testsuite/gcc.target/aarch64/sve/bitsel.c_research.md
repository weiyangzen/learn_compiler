# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/bitsel.c

## Purpose
GCC SVE test that validates either code generation, diagnostics, or runtime behavior for the specific source construct in this file.

## Important APIs/Data Structures
- Macros/template machinery: OPNBSL, OPBSL1N, OPBSL2N, N, TYPE, TEST, TEST_ALL.
- Key attributes: noinline, noclone.

## Control Flow
- The dominant control flow is one or more scalar loops written in a vectorizable form; GCC is expected to recognize the pattern and lower it to SVE instructions.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: stdint.h.
- DejaGnu contract: dg-options "-O2 -mcpu=neoverse-v2 --param aarch64-autovec-preference=asimd-only".

## Integration Points
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Build flags: `-O2 -mcpu=neoverse-v2 --param aarch64-autovec-preference=asimd-only`.
- Assembler signals checked: `nbsl z[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d`; `bsl1n z[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d`; `bsl2n z[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d, z[0-9]+\.d`.
