# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/explicit-relocs-auto-single-load-store.c

## Purpose
This file is a GCC testsuite compile-only testcase named `explicit-relocs-auto-single-load-store.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It locks down LoongArch relocation, code-model, or external call/addressing sequences, where assembler shape is the intended oracle. The visible callable surface is load_a, load_b, load_c, store_a, store_b. Scenario-shaping compiler options include -O2 -march=loongarch64 -mabi=lp64d -mexplicit-relocs=auto.

## Important APIs/data structures
- Function definitions in the file: load_a, load_b, load_c, store_a, store_b.
- Global objects or file-scope declarations participating in the test: a, b, c.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 3 `return` site(s).
- Final validation is delegated to testsuite scans such as la.local, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are load_a, load_b, load_c, store_a, store_b.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -march=loongarch64 -mabi=lp64d -mexplicit-relocs=auto.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially la.local, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate la.local while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=loongarch64 -mabi=lp64d -mexplicit-relocs=auto.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "la.local" } } */.
