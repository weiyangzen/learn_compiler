# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/singleton_intrinsics_1.c

## Purpose
This file is a singleton-lane NEON intrinsic coverage test. Test the [u]int64x1_t intrinsics. It exercises `vadd_u64` and related helpers such as `vadd_s64`, `vabs_s64`, `vceq_s64`.

## Important APIs/Data Structures
Top-level functions: `test_vadd_u64`, `test_vadd_s64`, `test_vabs_s64`, `test_vceq_s64`, `test_vceqz_s64`, `test_vcge_s64`, `test_vcle_s64`, `test_vcgez_s64`. Key intrinsics/built-ins: `vadd_u64`, `vadd_s64`, `vabs_s64`, `vceq_s64`, `vcge_s64`, `vcle_s64`, `vcge_u64`, `vcgt_s64`, `vclt_s64`, `vcgt_u64`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is wrapper-style and deliberately shallow: each test function forwards its arguments to a single intrinsic or builtin form, leaving DejaGnu assembler matching to validate the backend lowering.

## Dependencies
Headers: `arm_neon.h`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `vadd_u64` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do assemble }`; `{ dg-options "-O2 -dp --save-temps" }`; `{ dg-final { scan-assembler-times "\\tadd\\td\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tabs\\td\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmge\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tcmge\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times "\\tadd\\td\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tabs\\td\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmeq\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmge\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 2 } }`; `{ dg-final { scan-assembler-times "\\tcmge\\td\[0-9\]+, d\[0-9\]+, #?0" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmhs\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 1 } }`; `{ dg-final { scan-assembler-times "\\tcmgt\\td\[0-9\]+, d\[0-9\]+, d\[0-9\]+" 2 } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
