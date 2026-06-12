# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/asrdiv_1.c

## Purpose
Vectorizer-focused test that drives a scalar source pattern through GCC and checks tree-dump or assembler evidence for the intended SVE lowering.

## Important APIs/Data Structures
- Macros/template machinery: SIGNED, DIV, MOD, TEMPLATE, DIVMOD.
- Key attributes: noinline, noclone.

## Control Flow
- The dominant control flow is one or more scalar loops written in a vectorizable form; GCC is expected to recognize the pattern and lower it to SVE instructions.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.
- The vectorizer dump is also part of the control path: the test only passes if GCC records the expected transformation in the requested dump file.

## Dependencies
- Includes: stdint.h.
- DejaGnu contract: dg-do compile; dg-options "-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps".
- Build behavior depends on GCC vectorization passes being enabled via `-ftree-vectorize`.

## Integration Points
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.
- Also integrates with tree-dump validation, tying this file to GCC middle-end vectorizer diagnostics rather than only final assembly.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-O2 -ftree-vectorize -fdump-tree-vect-details --save-temps`.
- Assembler signals checked: `movprfx z[0-9]+, z[0-9]+`; `asrd z[0-9]+\.b, p[0-9]+/m, z[0-9]+\.b, #5`; `lsl z[0-9]+\.b, z[0-9]+\.b, #5`; `sub z[0-9]+\.b, z[0-9]+\.b, z[0-9]+\.b`.
