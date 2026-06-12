# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sm3_sm4.c

## Purpose
This file is a crypto intrinsic lowering test for Arm SM3/SM4 instructions. Primary entry points include `test_vsm3ss1q_u32`, `test_vsm3tt1aq_u32`, `test_vsm3tt1bq_u32`. It exercises `vsm4eq_u32` and related helpers such as `vsm3ss1q_u32`, `vsm3tt1aq_u32`, `vsm3tt1bq_u32`.

## Important APIs/Data Structures
Top-level functions: `test_vsm3ss1q_u32`, `test_vsm3tt1aq_u32`, `test_vsm3tt1bq_u32`, `test_vsm3tt2aq_u32`, `test_vsm3tt2bq_u32`, `test_vsm3partw1q_u32`, `test_vsm3partw2q_u32`, `test_vsm4eq_u32`. Key intrinsics/built-ins: `vsm4eq_u32`, `vsm3ss1q_u32`, `vsm3tt1aq_u32`, `vsm3tt1bq_u32`, `vsm3tt2aq_u32`, `vsm3tt2bq_u32`, `vsm4ekeyq_u32`, `vsm3partw1q_u32`, `vsm3partw2q_u32`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is wrapper-style and deliberately shallow: each test function forwards its arguments to a single intrinsic or builtin form, leaving DejaGnu assembler matching to validate the backend lowering.

## Dependencies
Headers: `arm_neon.h`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `vsm4eq_u32` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-march=armv8.4-a+sm4" }`; `{ dg-final { scan-assembler-times "sm3ss1\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt1a\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[3\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt1b\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[1\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt2a\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[2\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt2b\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[3\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3partw1\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times "sm3ss1\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt1a\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[3\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt1b\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[1\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt2a\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[2\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3tt2b\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s\\\[3\\\]" 1 } }`; `{ dg-final { scan-assembler-times "sm3partw1\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1 } }`; `{ dg-final { scan-assembler-times "sm3partw2\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s, v\[0-9\]+\.4s" 1 } }`; `{ dg-final { scan-assembler-times "sm4e\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s" 1 } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
