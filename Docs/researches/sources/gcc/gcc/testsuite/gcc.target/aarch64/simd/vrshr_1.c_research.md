# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vrshr_1.c

## Purpose
This file is a focused AArch64 SIMD intrinsic regression test. ** foo1: ** srsra v0\.16b, v1\.16b, 3 ** ret It exercises `vaddq_s8` and related helpers such as `vaddq_u8`, `vrshrq_n_s8`, `vrsraq_n_s8`.

## Important APIs/Data Structures
Top-level functions: `foo1`, `foo2`, `foo3`, `foo4`. Key intrinsics/built-ins: `vaddq_s8`, `vaddq_u8`, `vrshrq_n_s8`, `vrsraq_n_s8`, `vrshrq_n_u8`, `vrsraq_n_u8`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is wrapper-style and deliberately shallow: each test function forwards its arguments to a single intrinsic or builtin form, leaving DejaGnu assembler matching to validate the backend lowering.

## Dependencies
Headers: `arm_neon.h`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `vaddq_s8` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-additional-options "-O" }`; `{ dg-final { check-function-bodies "**" "" "" } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { check-function-bodies "**" "" "" } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
