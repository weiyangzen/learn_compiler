# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bic_imm_1.c

## Purpose
This file belongs to the AArch64 `bic`/`bics` regression family. It checks either pure `bic` formation, vector immediate encodings, or flag-setting `bics` selection in conditions and result-producing expressions.

## Important APIs/Data Structures
Important local functions are `bic_6`; `bic_7`; `bic_8`; `bic_9`; `bic_10`; `bic_11`; `CHECK`. Depending on the file, the key source constructs are boolean arithmetic, `__builtin_shuffle`, vector loops, or explicit conditions designed to expose `bic`/`bics` patterns. Locally visible functions: `bic_6`; `bic_7`; `bic_8`; `bic_9`; `bic_10`; `bic_11`; `CHECK`.

## Control Flow
Compile-only variants emit one or more simple helpers and then use comment-regex or `scan-assembler` checks to pin the exact instruction sequence. Run variants add a `main` function that computes expected values and calls `abort` if the optimized program result deviates.

## Dependencies
Dependencies are the AArch64 backend pattern matchers and the file-local optimization options. Vector immediate variants also depend on `-ftree-vectorize` and on the immediate classes accepted by AArch64 AdvSIMD instructions. Target features are also adjusted locally with `#pragma GCC target`. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
These tests integrate with target combines for complement-and-mask patterns, zero-register flag-setting idioms, and AdvSIMD immediate materialization. The `bics_*` files also exercise the condition-code path where the flags are consumed immediately after the logical operation.

## Risks
Instruction-specific expectations are intentionally strict and can be upset by equivalent but differently ordered transforms. The run variants also mix semantic coverage with codegen expectations.

## Test/Build Signals
Execution mode: `/* { dg-do assemble } */`. Target/options gates: `/* { dg-options "-O2 --save-temps -ftree-vectorize" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler "bic\\tv\[0-9\]+.4s, #171" } } */`; `/* { dg-final { scan-assembler "bic\\tv\[0-9\]+.4s, #205, lsl #8" } } */`; `/* { dg-final { scan-assembler "bic\\tv\[0-9\]+.4s, #239, lsl #16" } } */`; `/* { dg-final { scan-assembler "bic\\tv\[0-9\]+.4s, #18, lsl #24" } } */`; `/* { dg-final { scan-assembler "bic\\tv\[0-9\]+.8h, #52" } } */`; `/* { dg-final { scan-assembler "bic\\tv\[0-9\]+.8h, #86, lsl #8" } } */`.
