# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bics_3.c

## Purpose
This file belongs to the AArch64 `bic`/`bics` regression family. It checks either pure `bic` formation, vector immediate encodings, or flag-setting `bics` selection in conditions and result-producing expressions.

## Important APIs/Data Structures
Important local functions are `bics_si_test`; `bics_si_test2`; `bics_di_test`; `bics_di_test2`; `main`; `__attribute__`. Depending on the file, the key source constructs are boolean arithmetic, `__builtin_shuffle`, vector loops, or explicit conditions designed to expose `bic`/`bics` patterns. Locally visible functions: `bics_si_test`; `bics_si_test2`; `bics_di_test`; `bics_di_test2`; `main`; `__attribute__`. Important local types: `typedef long long s64;`.

## Control Flow
Compile-only variants emit one or more simple helpers and then use comment-regex or `scan-assembler` checks to pin the exact instruction sequence. Run variants add a `main` function that computes expected values and calls `abort` if the optimized program result deviates.

## Dependencies
Dependencies are the AArch64 backend pattern matchers and the file-local optimization options. Vector immediate variants also depend on `-ftree-vectorize` and on the immediate classes accepted by AArch64 AdvSIMD instructions.

## Integration Points
These tests integrate with target combines for complement-and-mask patterns, zero-register flag-setting idioms, and AdvSIMD immediate materialization. The `bics_*` files also exercise the condition-code path where the flags are consumed immediately after the logical operation.

## Risks
Instruction-specific expectations are intentionally strict and can be upset by equivalent but differently ordered transforms. The run variants also mix semantic coverage with codegen expectations.

## Test/Build Signals
Execution mode: `/* { dg-do run } */`. Target/options gates: `/* { dg-options "-O2 --save-temps" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "bics\twzr, w\[0-9\]+, w\[0-9\]+" 2 } } */`; `/* { dg-final { scan-assembler-times "bics\twzr, w\[0-9\]+, w\[0-9\]+, lsl 2" 1 } } */`; `/* { dg-final { scan-assembler-times "bics\txzr, x\[0-9\]+, x\[0-9\]+" 2 } } */`; `/* { dg-final { scan-assembler-times "bics\txzr, x\[0-9\]+, x\[0-9\]+, lsl 2" 1 } } */`.
