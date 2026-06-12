# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/addsub_1.c

## Purpose
Compile-time code-generation test that matches function bodies against expected SVE instruction shapes emitted by GCC.

## Important APIs/Data Structures
- Functions under test: f1, d1, e1.

## Control Flow
- The dominant control flow is one or more scalar loops written in a vectorizable form; GCC is expected to recognize the pattern and lower it to SVE instructions.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- DejaGnu contract: dg-do compile; dg-options "-Ofast".

## Integration Points
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Primary mode: `compile`.
- Build flags: `-Ofast`.
- Function-body matching is enabled through `check-function-bodies`, so exact normalized instruction sequences are part of the pass criteria.
