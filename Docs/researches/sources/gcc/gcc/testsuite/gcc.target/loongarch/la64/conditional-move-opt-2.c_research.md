# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/conditional-move-opt-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `conditional-move-opt-2.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is primarily a backend code-generation regression: the source creates a narrow pattern, and DejaGnu scans the assembly or dump artifacts to catch future lowering changes. The visible callable surface is test_ge, test_ltz, test_lez, test_gez. Scenario-shaping compiler options include -O2 --param max-rtl-if-conversion-insns=1.

## Important APIs/data structures
- Function definitions in the file: test_ge, test_ltz, test_lez, test_gez.
- External symbols referenced or redeclared: lr.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 4 `if` condition(s).
- Final validation is delegated to testsuite scans such as maskeqz, masknez, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test_ge, test_ltz, test_lez, test_gez.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 --param max-rtl-if-conversion-insns=1.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially maskeqz, masknez, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate maskeqz, masknez while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 --param max-rtl-if-conversion-insns=1.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "maskeqz" } } */, /* { dg-final { scan-assembler-not "masknez" } } */.
