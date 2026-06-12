# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vst4q_lane_s64_indices_1.c

## Purpose
This is a negative AdvSIMD lane-immediate test for `vst4q_lane_s64`. It compiles a single helper, `f_vst4q_lane_s64`, that intentionally passes out-of-range lane constants so GCC must reject the intrinsic at compile time rather than silently truncating the lane selector.

## Important APIs/Data Structures
The file is built around `<arm_neon.h>`, the lane store intrinsic `vst4q_lane_s64`, and the vector/pointer types appearing in `f_vst4q_lane_s64`. The only substantive data structure is the intrinsic argument type itself; there is no runtime harness. Headers/templates referenced: `<arm_neon.h>`. Locally visible functions: `f_vst4q_lane_s64`. Notable builtin/intrinsic calls: `vst4q_lane_s64`.

## Control Flow
Control flow is trivial: `f_vst4q_lane_s64` performs the bad intrinsic calls and returns. The real behavior lives in the `dg-error` directives, which bind each call site to a specific range-check diagnostic: /* { dg-error "lane 2 out of range 0 - 1" "" { target *-*-* } 0 } */; /* { dg-error "lane -1 out of range 0 - 1" "" { target *-*-* } 0 } */.

## Dependencies
Dependencies are limited to `<arm_neon.h>` plus target gating in the DejaGnu directives. Feature-specific variants add BF16 or FP16 requirements through the source comments rather than through helper code. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
This test integrates with GCC's AArch64 ACLE/NEON front end, specifically the immediate-operand validation path for lane-qualified intrinsics. It also depends on DejaGnu matching the exact diagnostic text emitted by the compiler.

## Risks
The main fragility is diagnostic text drift: changing the wording of range errors, accepted lane bounds, or skip conditions will fail the test even if the underlying semantic check still exists. The AArch32 skip directives in some variants are another portability constraint.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } } */`; `/* { dg-skip-if "" { arm*-*-* } } */`. Expected diagnostics: `/* { dg-error "lane 2 out of range 0 - 1" "" { target *-*-* } 0 } */`; `/* { dg-error "lane -1 out of range 0 - 1" "" { target *-*-* } 0 } */`.
