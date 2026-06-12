# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/debug_4.c

## Purpose
ACLE intrinsic coverage test that compiles calls around svbool_t, svorr_z, svpfalse and checks that GCC lowers them to the intended SVE semantics.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svorr_z, svpfalse.
- Functions under test: g, f.
- Key attributes: noipa.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-options "-O -g -msve-vector-bits=512".
- The test constrains vector length with `-msve-vector-bits=512` to make code generation deterministic.

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.

## Risks
- The main risk surface is GCC backend or ACLE evolution changing lowering details that this targeted regression test assumes.

## Test/Build Signals
- Build flags: `-O -g -msve-vector-bits=512`.
