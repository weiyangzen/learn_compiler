# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/larch-frecipe-builtin.c

## Purpose
This file is a GCC testsuite compile-only testcase named `larch-frecipe-builtin.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is test_frecipe_s, __builtin_loongarch_frecipe_s, test_frecipe_d, __builtin_loongarch_frecipe_d, test_frsqrte_s, __builtin_loongarch_frsqrte_s, test_frsqrte_d, __builtin_loongarch_frsqrte_d. Scenario-shaping compiler options include -mfrecipe.

## Important APIs/data structures
- Function definitions in the file: test_frecipe_s, test_frecipe_d, test_frsqrte_s, test_frsqrte_d.
- Target-specific builtin or intrinsic entry points: __builtin_loongarch_frecipe_s, __builtin_loongarch_frecipe_d, __builtin_loongarch_frsqrte_s, __builtin_loongarch_frsqrte_d.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 4 `return` site(s).
- Final validation is delegated to testsuite scans such as test_frecipe_s:.*frecipe\\.s.*test_frecipe_s, test_frecipe_d:.*frecipe\\.d.*test_frecipe_d, test_frsqrte_s:.*frsqrte\\.s.*test_frsqrte_s, test_frsqrte_d:.*frsqrte\\.d.*test_frsqrte_d, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test_frecipe_s, __builtin_loongarch_frecipe_s, test_frecipe_d, __builtin_loongarch_frecipe_d, test_frsqrte_s, __builtin_loongarch_frsqrte_s, test_frsqrte_d, __builtin_loongarch_frsqrte_d.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -mfrecipe.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially test_frecipe_s:.*frecipe\\.s.*test_frecipe_s, test_frecipe_d:.*frecipe\\.d.*test_frecipe_d, test_frsqrte_s:.*frsqrte\\.s.*test_frsqrte_s, test_frsqrte_d:.*frsqrte\\.d.*test_frsqrte_d, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_loongarch_frecipe_s, __builtin_loongarch_frecipe_d, __builtin_loongarch_frsqrte_s, __builtin_loongarch_frsqrte_d integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate test_frecipe_s:.*frecipe\\.s.*test_frecipe_s, test_frecipe_d:.*frecipe\\.d.*test_frecipe_d, test_frsqrte_s:.*frsqrte\\.s.*test_frsqrte_s, test_frsqrte_d:.*frsqrte\\.d.*test_frsqrte_d while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mfrecipe.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "test_frecipe_s:.*frecipe\\.s.*test_frecipe_s" 1 } } */, /* { dg-final { scan-assembler-times "test_frecipe_d:.*frecipe\\.d.*test_frecipe_d" 1 } } */, /* { dg-final { scan-assembler-times "test_frsqrte_s:.*frsqrte\\.s.*test_frsqrte_s" 1 } } */, /* { dg-final { scan-assembler-times "test_frsqrte_d:.*frsqrte\\.d.*test_frsqrte_d" 1 } } */.
