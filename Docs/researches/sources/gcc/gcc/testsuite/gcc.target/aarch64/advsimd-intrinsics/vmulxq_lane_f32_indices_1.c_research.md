# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vmulxq_lane_f32_indices_1.c

## Purpose
- This is a compile-only negative test for `vmulxq_lane_f32`. It verifies that GCC rejects invalid lane immediates during builtin validation instead of accepting or silently reinterpreting them.
- The test is aimed at frontend/semantic checking, not runtime correctness.

## Important APIs/Data Structures
- Primary API under test: `vmulxq_lane_f32` inside `f_vmulxq_lane_f32`.
- `dg-error` comments encode the expected diagnostic points directly beside the bad calls.
- Headers observed: `arm_neon.h`.

## Control Flow
- `f_vmulxq_lane_f32` declares a temporary result and performs only invalid intrinsic calls.
- The function uses deliberately bad lane values: value -1 expected range 0 - 1; value 2 expected range 0 - 1.
- There is no `main`, no result buffer, and no runtime oracle because the desired outcome is a compilation diagnostic.

## Dependencies
- Depends on `arm_neon.h` for the intrinsic declarations and on the GCC DejaGnu harness for compile-only execution and message matching.
- Build gating in the file body: `/* { dg-do compile } */` `/* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } } */` `/* { dg-skip-if "" { arm*-*-* } } */` `/* { dg-error "lane -1 out of range 0 - 1" "" { target *-*-* } 0 } */` `/* { dg-error "lane 2 out of range 0 - 1" "" { target *-*-* } 0 } */`

## Integration Points
- Exercises the AArch64 AdvSIMD builtin argument validator, especially the immediate-lane range logic for lane and laneq forms.
- The `dg-skip-if` around `-fno-fat-lto-objects` shows the test is also shaped by testsuite infrastructure rather than by runtime dependencies.

## Risks
- The test is brittle against wording changes in diagnostics because the expected message text is embedded in comments.
- It only covers invalid immediates; a regression that preserves diagnostics but miscompiles valid lanes would not be caught here.
- The small helper function shape means it does not probe optimization, register allocation, or execution semantics.

## Test/Build Signals
- `dg-do compile` marks it as a pure compile-phase test.
- `dg-error` directives are the pass/fail oracle.
- Additional harness directives present: `/* { dg-do compile } */` `/* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } } */` `/* { dg-skip-if "" { arm*-*-* } } */` `/* { dg-error "lane -1 out of range 0 - 1" "" { target *-*-* } 0 } */` `/* { dg-error "lane 2 out of range 0 - 1" "" { target *-*-* } 0 } */`
