# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/ext-dce-promote-2.c

## Purpose
Targets an optimization pass regression around extend/shift simplification or dead-code elimination, using compact helper patterns that are easy for RTL or GIMPLE dumps to recognize.

## Important APIs/Data Structures
- Test entry points: `test_add`, `test_sub`, `test_and`, `test_ior`, `test_xor`, `test_neg`, `test_not`, `test_sll`, and 3 more. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `short`, `int`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`test_add`, `test_sub`, `test_and`, `test_ior`, `test_xor`, `test_neg`, plus 5 additional helper/wrapper function(s)) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 0 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Skip conditions: `{ dg-skip-if "" { *-*-* } { "-flto" } }`.
- Compiler options under test: `{ dg-options "-O2 -march=rv64gc_zba_zbb -mabi=lp64d -fdump-rtl-ext_dce" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-rtl-dump "Successfully promoted to:" "ext_dce" } }`, `{ dg-final { scan-assembler "sh1add\t" } }`, `{ dg-final { scan-assembler "sh3add\t" } }`, `{ dg-final { scan-assembler-not "\\taddw\t" } }`, and additional final scans.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.
- Optimization level matters here; the file already encodes exclusions for modes where the optimizer would not form the expected pattern, so pass-pipeline changes are a concrete regression risk.
- The test is ABI-width sensitive. RV32/RV64 differences, soft-float versus hard-float selection, or type-lowering tweaks can change calling convention details and invalidate the expectation.

## Test/Build Signals
- Action: `{ dg-do compile }`.
- Options: `{ dg-options "-O2 -march=rv64gc_zba_zbb -mabi=lp64d -fdump-rtl-ext_dce" }`.
- Skip rules: `{ dg-skip-if "" { *-*-* } { "-flto" } }`.
- Final verification: `{ dg-final { scan-rtl-dump "Successfully promoted to:" "ext_dce" } }`; `{ dg-final { scan-assembler "sh1add\t" } }`; `{ dg-final { scan-assembler "sh3add\t" } }`; `{ dg-final { scan-assembler-not "\\taddw\t" } }`; `{ dg-final { scan-assembler-not "\\tsubw\t" } }`; `{ dg-final { scan-rtl-dump "Skipping standalone promotion" "ext_dce" } }`; `{ dg-final { scan-assembler "\\tsrliw\t" } }`.
