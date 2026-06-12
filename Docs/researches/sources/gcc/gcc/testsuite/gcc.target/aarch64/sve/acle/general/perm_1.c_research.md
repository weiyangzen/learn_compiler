# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/perm_1.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svbfloat16_t, svreinterpret_bf16_f32, svdup_n_f32 and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svbfloat16_t, svreinterpret_bf16_f32, svdup_n_f32, svzip2_bf16, svuzp1_bf16.
- Functions under test: foo.
- Key attributes: arm_sve_vector_bits(32 * 8.
- Fixed-length SVE type attributes appear via `arm_sve_vector_bits(32 * 8)` to constrain the test to a specific vector width.
- Primary data structures are sizeless SVE vector types from `<arm_sve.h>` together with ordinary scalar arrays or scalars that feed the test.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-options "-O2 -msve-vector-bits=256".
- The test constrains vector length with `-msve-vector-bits=256` to make code generation deterministic.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.

## Test/Build Signals
- Build flags: `-O2 -msve-vector-bits=256`.
- Assembler signals checked: `uzp1`; `zip2`; `tbl`.
