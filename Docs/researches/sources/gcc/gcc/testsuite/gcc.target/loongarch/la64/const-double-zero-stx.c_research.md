# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/const-double-zero-stx.c

## Purpose
This file is a GCC testsuite compile-only testcase named `const-double-zero-stx.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It uses a compact set of helper functions to pin one LoongArch lowering choice or ABI edge case. The visible callable surface is test_f, test_d. Scenario-shaping compiler options include -O2 -maddr-reg-reg-cost=1.

## Important APIs/data structures
- Function definitions in the file: test_f, test_d.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Named function entry points participating directly in this flow are test_f, test_d.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -maddr-reg-reg-cost=1.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -maddr-reg-reg-cost=1.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times {stx\..\t\$r0} 2 } } */.
