# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vqdmulhs_lane_s32.c

## Purpose
This file is a focused AArch64 intrinsic/code-generation regression test. Test the vqdmulhs_lane_s32 AArch64 SIMD intrinsic. It exercises `vqdmulhs_lane_s32`.

## Important APIs/Data Structures
Top-level functions: `main`. Key intrinsics/built-ins: `vqdmulhs_lane_s32`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is runtime-oriented: setup code prepares literals or vectors, calls the target helper or intrinsic, compares the observed result with an expected value, and calls `abort()` on mismatch. Successful execution is therefore part of the contract in addition to any post-build assembler scan.

## Dependencies
Headers: `arm_neon.h`, `stdio.h`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`. Runtime checks depend on `abort()` to turn semantic mismatches into test failures.

## Integration Points
It exercises GCC's lowering for `vqdmulhs_lane_s32` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics. Runtime tests usually cover only one or a few carefully chosen literals, which limits behavioral coverage even when they catch past regressions.

## Test/Build Signals
DejaGnu signals: `{ dg-do run }`; `{ dg-options "-save-temps -O3" }`; `{ dg-final { scan-assembler-times "sqdmulh\[ \t\]+\[sS\]\[0-9\]+, ?\[sS\]\[0-9\]+, ?(?:\[sS\]\[0-9\]+|\[vV\]\[0-9\]+\.\[sS\]\\\[0\\\])\n" 1 } }`; `{ dg-final { scan-assembler-times "sqdmulh\[ \t\]+\[sS\]\[0-9\]+, ?\[sS\]\[0-9\]+, ?\[vV\]\[0-9\]+\.\[sS\]\\\[1\\\]\n" 1 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times "sqdmulh\[ \t\]+\[sS\]\[0-9\]+, ?\[sS\]\[0-9\]+, ?(?:\[sS\]\[0-9\]+|\[vV\]\[0-9\]+\.\[sS\]\\\[0\\\])\n" 1 } }`; `{ dg-final { scan-assembler-times "sqdmulh\[ \t\]+\[sS\]\[0-9\]+, ?\[sS\]\[0-9\]+, ?\[vV\]\[0-9\]+\.\[sS\]\\\[1\\\]\n" 1 } }`. The test additionally requires successful execution without calling `abort()`.
