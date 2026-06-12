# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_2.c

## Purpose
GCC SVE test that validates either code generation, diagnostics, or runtime behavior for the specific source construct in this file.

## Important APIs/Data Structures
- Macros/template machinery: FACTOR.
- Local source/header dependencies from the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_1.c.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: adr_1.c.
- DejaGnu contract: dg-do compile; dg-options "-O2 -ftree-vectorize".
- Companion linkage within the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_2_run.c.
- Build behavior depends on GCC vectorization passes being enabled via `-ftree-vectorize`.

## Integration Points
- Has a paired runtime or compile-time companion in the listed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/adr_2_run.c.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2 -ftree-vectorize`.
- Assembler signals checked: `add z[0-9]+\.b,`; `lsl z[0-9]+\.b,`; `adr z[0-9]+\.b,`; `add z[0-9]+\.h,`.
