# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/strided_2.c

## Purpose
This file extends the strided SME2 tuple-store coverage from `strided_1.c` by adding clamp operands loaded with `ld1rqw` and by performing two consecutive transposition/store phases. The goal is to prove the backend can keep the tuple dataflow clean across repeated clamps and still avoid spurious `mov z` traffic.

## Important APIs/Data Structures
- Key ACLE primitives include `svcount_t, svptrue_c32, svint32x4_t, svld1_vnum_x4, svint32_t, svld1rq, svptrue_b32, svclamp, and 3 more` and tuple type `svcount_t, svint32x4_t, svint32_t`.
- The single entry point `test1` is marked `__arm_streaming` and compiled under `#pragma GCC target "+sme2"`.
- The final negative signal is `scan-assembler-not {\tmov\tz}`, which specifically guards against unnecessary vector register copies.

## Control Flow
`test1` loads four x4 tuples from `src1`, loads two replicated clamp vectors from `src2`, clamps all four tuples, stores eight strided groups to `dest`, repeats the pattern for `src3`, and stores another eight groups. There are no branches; the interesting flow is the repetition of load-clamp-store phases and the asm regex that ensures they stay in a compact form.

## Dependencies
- Depends on `<arm_sme.h>` and the SME2 target pragma.
- Uses `check-function-bodies` plus an extra `scan-assembler-not` directive to constrain code shape more tightly than the base strided test.

## Integration Points
This test integrates ACLE tuple intrinsics, replicated-load lowering (`svld1rq`), clamp instruction selection, and the AArch64 backend's store-lane scheduling.

## Risks
Only one function is present, so coverage is dense but narrow. The negative `mov` scan is powerful for code-quality regressions, yet it may also fail on benign register-allocation changes that still preserve semantics.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2"`.
- Includes: `arm_sme.h`.
- Named asm/comment test blocks: 1 (`test1`).
- Asm scan directives: 1 `scan-assembler`, 1 `scan-assembler-not`.
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Build-shaping options are embedded in the source via `// { dg-options "-O2 -fno-schedule-insns -fno-schedule-insns2" }`.
- Representative matched asm mnemonics: `test1, ptrue, ld1w, ld1rqw, sclamp, st1w, ret`.
