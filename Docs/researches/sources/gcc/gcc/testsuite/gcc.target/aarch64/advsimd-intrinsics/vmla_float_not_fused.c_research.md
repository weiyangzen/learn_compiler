# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vmla_float_not_fused.c

## Purpose
- This file is a compile-only code-generation check that verifies the floating AdvSIMD multiply-accumulate/subtract intrinsics are lowered as separate multiply plus add/sub instructions rather than fused operations.
- It validates instruction selection, not numerical reference outputs.

## Important APIs/Data Structures
- Small wrapper functions expose the tested intrinsics directly: `foo_f32`, `fooq_f32`, `foo_n_f32`, `fooq_n_f32`, `foo_lane_f32`, `fooq_lane_f32`, `foo_laneq_f32`, `fooq_laneq_f32`, ....
- Observed intrinsic entry points: `vmla_f32`, `vmlaq_f32`, `vmla_n_f32`, `vmlaq_n_f32`, `vmla_lane_f32`, `vmlaq_lane_f32`, `vmla_laneq_f32`, `vmlaq_laneq_f32`, ....
- The file has no expected-data arrays; the oracle is assembler pattern matching.

## Control Flow
- Each wrapper returns the corresponding intrinsic call directly, which keeps the generated assembly easy to inspect.
- There is no runtime harness, no `main`, and no shared reference buffer.

## Dependencies
- Depends on `arm_neon.h` for the intrinsic declarations and on DejaGnu assembler scans for verification.
- File-local build directives: `/* { dg-do compile } */` `/* { dg-skip-if "" { arm*-*-* } } */` `/* { dg-final { scan-assembler-times {\tfmul\t} 10} }  */` `/* { dg-final { scan-assembler-times {\tfadd\t} 10} }  */`

## Integration Points
- This test sits at the boundary between GCC builtin expansion and AArch64 backend instruction selection.
- It is complementary to runtime tests: those prove semantics, while this file proves the backend does not introduce fused instructions for these APIs.

## Risks
- Assembler-count checks are brittle if the backend changes instruction scheduling or emits equivalent mnemonics with different textual forms.
- The test does not prove all call sites avoid fusion; it only samples the wrappers present in this file.
- No numerical behavior is checked here.

## Test/Build Signals
- `dg-do compile` drives a compile-only pass.
- `dg-final scan-assembler-times` assertions require `\tfmul\t` x10, `\tfadd\t` x10.
- Additional directives: `/* { dg-do compile } */` `/* { dg-skip-if "" { arm*-*-* } } */` `/* { dg-final { scan-assembler-times {\tfmul\t} 10} }  */` `/* { dg-final { scan-assembler-times {\tfadd\t} 10} }  */`
