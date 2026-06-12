# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/bf16_arith_1.c

## Purpose
ACLE intrinsic coverage test that compiles calls around sve2, sve and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: sve2, sve.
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
- Primary mode: `assemble { target aarch64_asm_sve-b16b16_ok`.
- Build flags: `-O3 --save-temps`.
- Assembler signals checked: `bfadd z[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h`; `bfsub z[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h`; `bfmul z[0-9]+\.h, p[0-7]/m, z[0-9]+\.h, z[0-9]+\.h`.
