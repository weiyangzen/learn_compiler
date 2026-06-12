# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/perm_6.c

## Purpose
Compile-time code-generation test that matches function bodies against expected SVE instruction shapes emitted by GCC.

## Important APIs/Data Structures
- ACLE intrinsics: svbool_t, svuzp1_b16, svptrue_b8, svptrue_b16, svuzp1_b32, svptrue_b32, svuzp1_b64, svptrue_b64.
- Functions under test: ptrue, ptrue, ptrue, ptrue, ptrue, ptrue.
- Primary data structures include SVE predicate vectors (`svbool_t`) and sizeless data vectors from `<arm_sve.h>`.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- After parsing and optimization, DejaGnu inspects emitted assembly or normalized function bodies to confirm the expected instruction selection and to reject forbidden fallback sequences.

## Dependencies
- Includes: arm_sve.h.
- DejaGnu contract: dg-options "-O2".

## Integration Points
- Exercises the ACLE SVE header interface that GCC provides for AArch64 targets.
- Integrates with the GCC testsuite post-processing stage that scans emitted assembly for required and forbidden instruction patterns.

## Risks
- Assembly-pattern assertions are brittle: harmless instruction scheduling, renaming, or peephole changes can require test updates even when semantics stay correct.
- Many cases depend on predicate granularity and implicit overload resolution, which are common sources of regressions when ACLE builtins or type checking changes.

## Test/Build Signals
- Build flags: `-O2`.
- Function-body matching is enabled through `check-function-bodies`, so exact normalized instruction sequences are part of the pass criteria.
