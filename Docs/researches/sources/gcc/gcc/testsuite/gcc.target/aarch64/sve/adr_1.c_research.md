# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_1.c

## Purpose
GCC SVE test that validates either code generation, diagnostics, or runtime behavior for the specific source construct in this file.

## Important APIs/Data Structures
- Macros/template machinery: FACTOR, LOOP, TEST_ALL.
- Key attributes: noipa.

## Control Flow
- The dominant control flow is one or more scalar loops written in a vectorizable form; GCC is expected to recognize the pattern and lower it to SVE instructions.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: stdint.h.
- DejaGnu contract: dg-do compile; dg-options "-O2 -ftree-vectorize".
- Companion linkage within the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_1_run.c.
- Build behavior depends on GCC vectorization passes being enabled via `-ftree-vectorize`.

## Integration Points
- Has a paired runtime or compile-time companion in the listed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_1_run.c.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2 -ftree-vectorize`.
- Assembler signals checked: `add z[0-9]+\.b,`; `adr z[0-9]+\.b,`; `add z[0-9]+\.h,`; `adr z[0-9]+\.h,`.
