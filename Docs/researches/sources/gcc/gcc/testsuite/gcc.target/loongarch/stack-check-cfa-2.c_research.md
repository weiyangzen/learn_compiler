# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/stack-check-cfa-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `stack-check-cfa-2.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It targets LoongArch stack-check and stack-clash style prologue generation, usually by forcing a specific frame pattern and then checking emitted CFA/prologue details. Scenario-shaping compiler options include -O2 -fstack-clash-protection --param stack-clash-protection-guard-size=16 -funwind-tables -fno-stack-protector.

## Important APIs/data structures
- The file intentionally exposes very little API surface; its contract is mostly the declaration syntax and embedded DejaGnu directives.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements supports_stack_clash_protection.
- Compiler-option dependencies encoded in-source: -O2 -fstack-clash-protection --param stack-clash-protection-guard-size=16 -funwind-tables -fno-stack-protector.
- Conditional skip or expected-failure filters: { *-*-*.
- Source-level include dependencies: "stack-check-prologue.h".
- Local macro definitions that shape the testcase: SIZE.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Stack-check files integrate closely with prologue expansion and CFA emission, so they probe the boundary between the generic stack-check pass and the LoongArch backend frame code.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.
- Prologue and CFA checks are sensitive to backend scheduling or frame-layout refactors, so legitimate implementation changes may require coordinated test updates.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -fstack-clash-protection --param stack-clash-protection-guard-size=16 -funwind-tables -fno-stack-protector.
- Effective-target gating: supports_stack_clash_protection.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {\.cfi_def_cfa_offset 1311232} 1 } } */, /* { dg-final { scan-assembler-times {\.cfi_def_cfa_offset 0} 1 } } */.
