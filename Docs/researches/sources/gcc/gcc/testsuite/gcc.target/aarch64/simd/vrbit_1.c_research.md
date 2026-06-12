# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vrbit_1.c

## Purpose
This file is a focused AArch64 SIMD intrinsic regression test. Primary entry points include `main`. It exercises `vrbit`.

## Important APIs/Data Structures
Top-level functions: `main`. Macro-driven structure: `TEST8`, `TEST16`. Key intrinsics/built-ins: `vrbit`. Vector/scalar data types come from `arm_neon.h` and are expressed as ACLE lane, vector, or polynomial types.

## Control Flow
Control flow is runtime-oriented: setup code prepares literals or vectors, calls the target helper or intrinsic, compares the observed result with an expected value, and calls `abort()` on mismatch. Successful execution is therefore part of the contract in addition to any post-build assembler scan.

## Dependencies
Headers: `arm_neon.h`. Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`. Runtime checks depend on `abort()` to turn semantic mismatches into test failures.

## Integration Points
It exercises GCC's lowering for `vrbit` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics. Runtime tests usually cover only one or a few carefully chosen literals, which limits behavioral coverage even when they catch past regressions.

## Test/Build Signals
DejaGnu signals: `{ dg-do run }`; `{ dg-options "-O2 --save-temps -fno-inline -fno-ipa-icf" }`; `{ dg-final { scan-assembler-times "rbit\[ \t\]+\[vV\]\[0-9\]+\.8\[bB\], ?\[vV\]\[0-9\]+\.8\[bB\]" 3 } }`; `{ dg-final { scan-assembler-times "rbit\[ \t\]+\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\]" 3 } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-times "rbit\[ \t\]+\[vV\]\[0-9\]+\.8\[bB\], ?\[vV\]\[0-9\]+\.8\[bB\]" 3 } }`; `{ dg-final { scan-assembler-times "rbit\[ \t\]+\[vV\]\[0-9\]+\.16\[bB\], ?\[vV\]\[0-9\]+\.16\[bB\]" 3 } }`. The test additionally requires successful execution without calling `abort()`.
