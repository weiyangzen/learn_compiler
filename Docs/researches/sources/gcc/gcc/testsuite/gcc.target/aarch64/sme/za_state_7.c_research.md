# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_7.c

## Purpose
This file tests locally-streaming ZA creation around real ACLE ZA read/write intrinsics. It ensures a function that writes horizontal ZA state, calls an external callee, and then reads ZA back will save and restore TPIDR2 state correctly and re-enter ZA mode the expected number of times.

## Important APIs/Data Structures
- Key intrinsics are `svbool_t, svptrue_b8, svint8_t, svindex_s8, svwrite_hor_za8_m, svread_hor_za8_m, svdup_s8, svptest_any, and 1 more` from `<arm_sme.h>`.
- The single function `test` is marked `__arm_new("za") __arm_locally_streaming`, which is the central contract being exercised.
- The observable result is a scalar error flag built from `svptest_any` and `svcmpne` after a readback compare.

## Control Flow
`test` builds an all-true predicate, synthesizes an expected byte pattern with `svindex_s8`, writes that pattern into ZA with `svwrite_hor_za8_m`, calls `callee`, reads the same ZA row back with `svread_hor_za8_m`, and returns whether any lane differs. The dg-final directives do not run the code; they inspect whether the backend emitted one save, one restore, and two `smstart za` entries.

## Dependencies
- Depends on `<arm_sme.h>` for ZA read/write intrinsics and predicate helpers.
- Uses scan-based final checks instead of `check-function-bodies`, so it is less rigid about surrounding code motion.

## Integration Points
This is an integration point between ACLE ZA memory-like intrinsics, local streaming mode, and GCC's save/restore protocol across an arbitrary call. It covers a more realistic dataflow than the pure state-call tests.

## Risks
The absence of execution means the numeric compare path is only descriptive; correctness is inferred from emitted state-management instructions. The scans also do not constrain every instruction between the save and restore points.

## Test/Build Signals
- Includes: `arm_sme.h`.
- Asm scan directives: 3 `scan-assembler`, 1 `scan-assembler-times`.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fno-optimize-sibling-calls -fomit-frame-pointer" }`.
