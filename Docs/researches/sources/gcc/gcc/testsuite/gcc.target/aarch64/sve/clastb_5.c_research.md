# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/clastb_5.c

## Purpose
Vectorizer-focused test that drives a scalar source pattern through GCC and checks tree-dump or assembler evidence for the intended SVE lowering.

## Important APIs/Data Structures
- Macros/template machinery: TYPE.
- Local source/header dependencies from the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/clastb_2.c.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.
- The vectorizer dump is also part of the control path: the test only passes if GCC records the expected transformation in the requested dump file.

## Dependencies
- Includes: clastb_2.c.
- DejaGnu contract: dg-options "-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps".
- Companion linkage within the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/clastb_5_run.c.
- Build behavior depends on GCC vectorization passes being enabled via `-ftree-vectorize`.

## Integration Points
- Has a paired runtime or compile-time companion in the listed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/clastb_5_run.c.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.
- Also integrates with tree-dump validation, tying this file to GCC middle-end vectorizer diagnostics rather than only final assembly.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `assemble { target aarch64_asm_sve_ok`.
- Build flags: `-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps`.
- Assembler signals checked: `clastb d[0-9]+, p[0-7], d[0-9]+, z[0-9]+\.d`.
- Tree-dump signals checked: `operating on partial vectors.` in `vect`.
