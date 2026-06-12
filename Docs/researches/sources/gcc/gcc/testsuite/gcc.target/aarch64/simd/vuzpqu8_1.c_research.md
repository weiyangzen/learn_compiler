# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vuzpqu8_1.c

## Purpose
This file is a focused AArch64 SIMD intrinsic regression test. Test the `vuzpq_u8' AArch64 SIMD intrinsic. It exercises `vuzpqu8`.

## Important APIs/Data Structures
Key intrinsics/built-ins: `vuzpqu8`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is wrapper-style and deliberately shallow: each test function forwards its arguments to a single intrinsic or builtin form, leaving DejaGnu assembler matching to validate the backend lowering.

## Dependencies
Headers: `arm_neon.h`, `vuzpqu8.x`. Runtime/vector test scaffolding comes from `vuzpqu8.x`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`.

## Integration Points
It exercises GCC's lowering for `vuzpqu8` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics.

## Test/Build Signals
DejaGnu signals: `{ dg-do run }`; `{ dg-options "-save-temps -fno-inline" }`; `{ dg-final { scan-assembler-times "uzp1\[ \t\]+v\[0-9\]+\.16b, ?v\[0-9\]+\.16b, ?v\[0-9\]+\.16b!?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 1 } }`; `{ dg-final { scan-assembler-times "uzp2\[ \t\]+v\[0-9\]+\.16b, ?v\[0-9\]+\.16b, ?v\[0-9\]+\.16b!?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 1 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times "uzp1\[ \t\]+v\[0-9\]+\.16b, ?v\[0-9\]+\.16b, ?v\[0-9\]+\.16b!?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 1 } }`; `{ dg-final { scan-assembler-times "uzp2\[ \t\]+v\[0-9\]+\.16b, ?v\[0-9\]+\.16b, ?v\[0-9\]+\.16b!?\(?:\[ \t\]+@\[a-zA-Z0-9 \]+\)?\n" 1 } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
