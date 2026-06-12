# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/ext-dce-1.c

## Purpose
Targets an optimization pass regression around extend/shift simplification or dead-code elimination, using compact helper patterns that are easy for RTL or GIMPLE dumps to recognize.

## Important APIs/Data Structures
- Test entry points: `unaligned_write32le`, `alone_encoder_init`. These are the observable units the DejaGnu harness compiles or executes.
- Notable types/data shapes: `char`, `int`, `uint8_t`, `uint32_t`, `void`. These types determine ABI width, sign-extension behavior, or floating-point mode in the generated code.

## Control Flow
The file uses a bank of compact wrappers (`unaligned_write32le`, `alone_encoder_init`) to trigger distinct lowering paths while keeping the surrounding control flow minimal. Across the file there are 0 loop construct(s), 2 conditional(s), and 0 ternary expression(s); most functions are single-purpose probes rather than reusable runtime logic.

## Dependencies
- Compiler options under test: `{ dg-options "-O2 -fdump-rtl-ext_dce" }`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than application code: its C bodies are compiled, preprocessed, or run under the directive set embedded in the source. Success is consumed by follow-on harness checks including `{ dg-final { scan-rtl-dump "Successfully transformed to:" "ext_dce" } }`.

## Risks
- This test is sensitive to backend pattern changes: a legitimate instruction-selection refactor can break the expected scan strings even when semantics stay correct.
- Target gating is part of the contract. Changes in extension naming, effective-target predicates, or default ABI selection can silently move the test out of the intended coverage lane.

## Test/Build Signals
- Options: `{ dg-options "-O2 -fdump-rtl-ext_dce" }`.
- Final verification: `{ dg-final { scan-rtl-dump "Successfully transformed to:" "ext_dce" } }`.
