# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/direct-extern-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `direct-extern-1.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It locks down LoongArch relocation, code-model, or external call/addressing sequences, where assembler shape is the intended oracle. The visible callable surface is f. Scenario-shaping compiler options include -mexplicit-relocs -mdirect-extern-access.

## Important APIs/data structures
- Function definitions in the file: f.
- External symbols referenced or redeclared: x.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 1 `return` site(s).
- Final validation is delegated to testsuite scans such as got, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are f.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -mexplicit-relocs -mdirect-extern-access.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially got, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate got while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mexplicit-relocs -mdirect-extern-access.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "got" } } */.
