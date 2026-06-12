# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vdup_lane_1.c

## Purpose
This file exists to test vdup_lane intrinsics work correctly. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `vdup_lane_1`.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Key intrinsic calls: `vdup_lane_mf8`, `vdup_n_mf8`, `vst1_mf8`, `vld1_mf8`, `vdupq_lane_mf8`, `vdupq_n_mf8`, `vst1q_mf8`, `vdup_lane_f32` Visible vector/scalar types: `uint8_t`, `float32_t`, `int8_t`, `int16_t`, `int32_t`, `int64_t` Locally defined entry points/helpers: `wrap_vdup_lane_mf8_0`, `wrap_vdup_lane_mf8_1`, `test_vdup_lane_mf8`, `wrap_vdupq_lane_mf8_0`, `wrap_vdupq_lane_mf8_1`, `test_vdupq_lane_mf8`, `wrap_vdup_lane_f32_0`, `wrap_vdup_lane_f32_1`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `wrap_vdup_lane_mf8_0`, `wrap_vdup_lane_mf8_1`, `test_vdup_lane_mf8`, `wrap_vdupq_lane_mf8_0`, `wrap_vdupq_lane_mf8_1`, `test_vdupq_lane_mf8`, `wrap_vdup_lane_f32_0`, `wrap_vdup_lane_f32_1`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "--save-temps -O1"`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.8b, v\[0-9\]+\.b\\\[0\\\]" 2 }`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.8b, v\[0-9\]+\.b\\\[1\\\]" 2 }`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.16b, v\[0-9\]+\.b\\\[0\\\]" 2 }`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.16b, v\[0-9\]+\.b\\\[1\\\]" 2 }`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.4h, v\[0-9\]+\.h\\\[0\\\]" 1 }`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.4h, v\[0-9\]+\.h\\\[1\\\]" 1 }`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.8h, v\[0-9\]+\.h\\\[0\\\]" 1 }`; `dg-final { scan-assembler-times "dup\\tv\[0-9\]+\.8h, v\[0-9\]+\.h\\\[1\\\]" 1 }`. Code-level signal comes from the presence of `wrap_vdup_lane_mf8_0`, `wrap_vdup_lane_mf8_1`, `test_vdup_lane_mf8`, `wrap_vdupq_lane_mf8_0`, `wrap_vdupq_lane_mf8_1`, `test_vdupq_lane_mf8`, `wrap_vdup_lane_f32_0`, `wrap_vdup_lane_f32_1`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test vdup_lane intrinsics work correctly.` | `Only two first cases are interesting.` | `Only two first cases are interesting.`.
