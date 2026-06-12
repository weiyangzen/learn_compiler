# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vqdmulls_laneq_s32.c

## Purpose
This file is a focused AArch64 intrinsic/code-generation regression test. Test the vqdmulls_laneq_s32 AArch64 SIMD intrinsic. It exercises `vqdmulls_laneq_s32`.

## Important APIs/Data Structures
Top-level functions: `t_vqdmulls_laneq_s32`. Key intrinsics/built-ins: `vqdmulls_laneq_s32`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is wrapper-style and deliberately shallow: each test function forwards its arguments to a single intrinsic or builtin form, leaving DejaGnu assembler matching to validate the backend lowering.

## Dependencies
Headers: `arm_neon.h`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `vqdmulls_laneq_s32` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-save-temps -O3 -fno-inline" }`; `{ dg-final { scan-assembler-times "sqdmull\[ \t\]+\[dD\]\[0-9\]+, ?\[sS\]\[0-9\]+, ?\[sS\]\[0-9\]\n" 1 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times "sqdmull\[ \t\]+\[dD\]\[0-9\]+, ?\[sS\]\[0-9\]+, ?\[sS\]\[0-9\]\n" 1 } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
