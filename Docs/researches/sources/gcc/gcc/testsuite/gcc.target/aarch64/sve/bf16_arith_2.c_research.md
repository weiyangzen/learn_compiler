# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/bf16_arith_2.c

## Purpose
ACLE intrinsic coverage test that compiles calls around sve2 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: sve2.
- Local source/header dependencies from the allowed set: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/bf16_arith_1.h.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: bf16_arith_1.h.
- DejaGnu contract: dg-options "-O3 --save-temps".

## Integration Points
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Build flags: `-O3 --save-temps`.
- Assembler signals checked: `bfadd`; `bfsub`; `bfmul`.
