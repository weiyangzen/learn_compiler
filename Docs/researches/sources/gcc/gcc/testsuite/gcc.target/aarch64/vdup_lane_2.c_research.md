# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vdup_lane_2.c

## Purpose
This file exists to test vdup_lane intrinsics work correctly. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `vdup_lane_2`.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Key intrinsic calls: `volatile`, `vdupb_lane_mf8`, `vdup_n_mf8`, `vst1_mf8`, `vdups_lane_f32`, `vld1_f32`, `vdupd_lane_f64`, `vld1_f64` Locally defined macros: `force_simd` Visible vector/scalar types: `uint8_t`, `float32_t`, `float64_t`, `int8_t`, `int16_t`, `uint16_t`, `int32_t`, `uint32_t` Locally defined entry points/helpers: `wrap_vdupb_lane_mf8_0`, `wrap_vdupb_lane_mf8_1`, `test_vdupb_lane_mf8`, `wrap_vdups_lane_f32_0`, `wrap_vdups_lane_f32_1`, `test_vdups_lane_f32`, `wrap_vdupd_lane_f64_0`, `test_vdupd_lane_f64`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `wrap_vdupb_lane_mf8_0`, `wrap_vdupb_lane_mf8_1`, `test_vdupb_lane_mf8`, `wrap_vdups_lane_f32_0`, `wrap_vdups_lane_f32_1`, `test_vdups_lane_f32`, `wrap_vdupd_lane_f64_0`, `test_vdupd_lane_f64`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "-O1 --save-temps"`; `dg-final { scan-assembler-not "dup\\tb\[0-9\]+, v\[0-9\]+\.b\\\[0\\\]" }`; `dg-final { scan-assembler-times "dup\\tb\[0-9\]+, v\[0-9\]+\.b\\\[1\\\]" 3 }`; `dg-final { scan-assembler-not "dup\\th\[0-9\]+, v\[0-9\]+\.h\\\[0\\\]" }`; `dg-final { scan-assembler-times "dup\\th\[0-9\]+, v\[0-9\]+\.h\\\[1\\\]" 2 }`; `dg-final { scan-assembler-times {fmov\ts0, s1} 1 }`; `dg-final { scan-assembler-times "dup\\ts\[0-9\]+, v\[0-9\]+\.s\\\[1\\\]" 3 }`; `dg-final { scan-assembler-not "dup\\td\[0-9\]+, v\[0-9\]+\.d\\\[0\\\]" }`. Code-level signal comes from the presence of `wrap_vdupb_lane_mf8_0`, `wrap_vdupb_lane_mf8_1`, `test_vdupb_lane_mf8`, `wrap_vdups_lane_f32_0`, `wrap_vdups_lane_f32_1`, `test_vdups_lane_f32`, `wrap_vdupd_lane_f64_0`, `test_vdupd_lane_f64`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test vdup_lane intrinsics work correctly.` | `No clobbers` | `Asm check for vdupb_lane_s8, vdupb_lane_u8, and vdupb_lane_mf8.`.
