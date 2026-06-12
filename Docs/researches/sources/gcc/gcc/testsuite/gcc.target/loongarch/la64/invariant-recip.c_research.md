# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/invariant-recip.c

## Purpose
This file is a GCC testsuite compile-only testcase named `invariant-recip.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is primarily a backend code-generation regression: the source creates a narrow pattern, and DejaGnu scans the assembly or dump artifacts to catch future lowering changes. The visible callable surface is nislfv_rain_plm. Scenario-shaping compiler options include -Ofast -march=loongarch64 -mabi=lp64d -mrecip -mfrecipe -fdump-rtl-loop2_invariant.

## Important APIs/data structures
- Function definitions in the file: nislfv_rain_plm.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 4 `for` loop(s), 1 `if` condition(s).
- Final validation is delegated to testsuite scans such as Decided to move dependent invariant, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Dump-based checks read backend artifacts from loop2_invariant to verify optimizer or RTL decisions after compilation.
- Named function entry points participating directly in this flow are nislfv_rain_plm.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -Ofast -march=loongarch64 -mabi=lp64d -mrecip -mfrecipe -fdump-rtl-loop2_invariant.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially Decided to move dependent invariant, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate Decided to move dependent invariant while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -Ofast -march=loongarch64 -mabi=lp64d -mrecip -mfrecipe -fdump-rtl-loop2_invariant.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump "Decided to move dependent invariant" "loop2_invariant" } } */.
- Dump-file expectations touch compiler phases named loop2_invariant.
