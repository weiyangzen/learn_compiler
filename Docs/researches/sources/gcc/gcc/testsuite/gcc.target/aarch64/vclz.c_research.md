# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vclz.c

## Purpose
This file exists to test vclz works correctly. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `vclz`.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Key intrinsic calls: `volatile` Test macros/templates: `CONCAT1`, `BUILD_TEST`, `U_BUILD_TEST` Locally defined macros: `TEST0`, `TEST1`, `TEST2`, `TEST3`, `TEST4`, `TEST5`, `TEST6`, `TEST7` Visible vector/scalar types: `int8_t`, `int16_t`, `int32_t`, `uint8_t`, `uint16_t`, `uint32_t` Locally defined entry points/helpers: `BUILD_TEST`, `test_vclz_s16`, `test_vclz_s32`, `test_vclzq_s8`, `test_vclzq_s16`, `test_vclzq_s32`, `test_vclz_u8`, `test_vclz_u16`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `BUILD_TEST`, `test_vclz_s16`, `test_vclz_s32`, `test_vclzq_s8`, `test_vclzq_s16`, `test_vclzq_s32`, `test_vclz_u8`, `test_vclz_u16`. Macro expansion is part of the control path through `CONCAT1`, `BUILD_TEST`, `U_BUILD_TEST`, which lets one source exercise many type or opcode variants without hand-writing every wrapper.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "-std=gnu99 -O3 -Wno-div-by-zero --save-temps"`; `dg-final { scan-assembler-times "clz\\tv\[0-9\]+\.8b, v\[0-9\]+\.8b" 2 }`; `dg-final { scan-assembler-times "clz\\tv\[0-9\]+\.4h, v\[0-9\]+\.4h" 2}`; `dg-final { scan-assembler-times "clz\\tv\[0-9\]+\.2s, v\[0-9\]+\.2s"  2 }`; `dg-final { scan-assembler-times "clz\\tv\[0-9\]+\.16b, v\[0-9\]+\.16b" 2 }`; `dg-final { scan-assembler-times "clz\\tv\[0-9\]+\.8h, v\[0-9\]+\.8h" 2 }`; `dg-final { scan-assembler-times "clz\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s" 2 }`. Code-level signal comes from the presence of `BUILD_TEST`, `test_vclz_s16`, `test_vclz_s32`, `test_vclzq_s8`, `test_vclzq_s16`, `test_vclzq_s32`, `test_vclz_u8`, `test_vclz_u16`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test vclz works correctly.` | `Tests in binary should look like:` | `unsigned inputs`.
