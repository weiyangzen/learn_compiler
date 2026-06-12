# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sls-mitigation/sls-miti-retbr-pacret.c

## Purpose
This file is a straight-line-speculation mitigation code-generation test. Primary entry points include `retbr_do_return_retaa`. It exercises `SLS hardening patterns`.

## Important APIs/Data Structures
Top-level functions: `retbr_do_return_retaa`. Key intrinsics/built-ins: `SLS hardening patterns`.

## Control Flow
Control flow enumerates several indirect-call, tail-call, return, switch-dispatch, trampoline, or longjmp shapes so the hardening pass sees multiple backend patterns. The interesting behavior is not the C result itself but whether the final assembly removes or guards vulnerable branch/return forms under the selected mitigation flags.

## Dependencies
Harness integration relies on DejaGnu directives such as `dg-do`, `dg-options`, and `dg-final`. Target-feature selection is part of the dependency surface through explicit `#pragma GCC target` or function-level `target` attributes.

## Integration Points
It exercises GCC's lowering for `SLS hardening patterns` and companion ACLE forms. Post-compilation validation is integrated directly into the testsuite via textual or regex-based inspection of emitted assembly. The SLS mitigation tests bridge code generation and security hardening flags, checking that mitigation passes rewrite indirect branches or returns as expected.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, instruction selection refinements, or formatting changes in emitted mnemonics. Security-mitigation checks intentionally focus on absence/presence of instruction forms, so they may miss subtler control-flow issues if the textual signature still matches.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile { target { ! ilp32 } } }`; `{ dg-additional-options "-mharden-sls=retbr -mbranch-protection=pac-ret -march=armv8.3-a" }`; `{ dg-final { scan-assembler-not {\t(br|ret|retaa|retab)\tx[0-9][0-9]?\n\t(?!dsb\tsy\n\tisb)} } }`; `{ dg-final { scan-assembler-not {ret\t} } }`. Notable expected diagnostics/assembly patterns: `{ dg-final { scan-assembler-not {\t(br|ret|retaa|retab)\tx[0-9][0-9]?\n\t(?!dsb\tsy\n\tisb)} } }`; `{ dg-final { scan-assembler-not {ret\t} } }`. The main build signal is successful compile/assemble plus the directive-driven postconditions.
