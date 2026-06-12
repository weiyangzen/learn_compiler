# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/va_arg.c

## Purpose
This file is a GCC testsuite compile-only testcase named `va_arg.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is test. Scenario-shaping compiler options include -O2.

## Important APIs/data structures
- Function definitions in the file: test.
- Target-specific builtin or intrinsic entry points: __builtin_va_arg, __builtin_va_start, __builtin_va_end.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 1 `return` site(s).
- Final validation is delegated to testsuite scans such as st.*r7, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially st.*r7, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_va_arg, __builtin_va_start, __builtin_va_end integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate st.*r7 while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "st.*r7" } } */.
