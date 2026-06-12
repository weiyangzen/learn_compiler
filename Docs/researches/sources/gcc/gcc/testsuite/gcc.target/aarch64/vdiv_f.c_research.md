# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vdiv_f.c

## Purpose
This file exists to test vdiv works correctly. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `vdiv_f`.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Key intrinsic calls: `volatile` Test macros/templates: `CONCAT1`, `RUN_TEST` Locally defined macros: `FLT_INFINITY`, `DBL_INFINITY`, `NAN`, `PI`, `PI_4`, `SQRT2`, `SQRT1_2`, `TESTA0` Visible vector/scalar types: `float32_t`, `float64_t` Locally defined entry points/helpers: `test_vdiv_f32`, `test_vdiv_f64`, `test_vdivq_f32`, `test_vdivq_f64`, `main`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `test_vdiv_f32`, `test_vdiv_f64`, `test_vdivq_f32`, `test_vdivq_f64`, `main`. Macro expansion is part of the control path through `CONCAT1`, `RUN_TEST`, which lets one source exercise many type or opcode variants without hand-writing every wrapper.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "-O3 --save-temps"`; `dg-final { scan-assembler-times "fdiv\\tv\[0-9\]+\.2s, v\[0-9\]+\.2s, v\[0-9\]+\.2s" 1 }`; `dg-final { scan-assembler-times "fdiv\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 }`; `dg-final { scan-assembler-times "fdiv\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1 }`; `dg-final { scan-assembler-times "fdiv\\tv\[0-9\]+\.2d, v\[0-9\]+\.2d, v\[0-9\]+\.2d" 1 }`. Code-level signal comes from the presence of `test_vdiv_f32`, `test_vdiv_f64`, `test_vdivq_f32`, `test_vdivq_f64`, `main`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test vdiv works correctly.` | `2^25+1, float has 24 significand bits` | `according to Single-precision floating-point format.`.
