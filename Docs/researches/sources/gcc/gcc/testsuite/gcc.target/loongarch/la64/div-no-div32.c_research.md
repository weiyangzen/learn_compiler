# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/div-no-div32.c

## Purpose
This file is a GCC testsuite compile-only testcase named `div-no-div32.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is primarily a backend code-generation regression: the source creates a narrow pattern, and DejaGnu scans the assembly or dump artifacts to catch future lowering changes. Scenario-shaping compiler options include -O2 -march=loongarch64 -mabi=lp64d.

## Important APIs/data structures
- The file intentionally exposes very little API surface; its contract is mostly the declaration syntax and embedded DejaGnu directives.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Final validation is delegated to testsuite scans such as div\.w, div\.wu, mod\.w, mod\.wu, slli\.w\[^\n\]*0, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -march=loongarch64 -mabi=lp64d.
- Source-level include dependencies: "div-div32.c".

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially div\.w, div\.wu, mod\.w, mod\.wu, slli\.w\[^\n\]*0, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate div\.w, div\.wu, mod\.w, mod\.wu, and 1 more while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=loongarch64 -mabi=lp64d.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "div\.w" } } */, /* { dg-final { scan-assembler "div\.wu" } } */, /* { dg-final { scan-assembler "mod\.w" } } */, /* { dg-final { scan-assembler "mod\.wu" } } */, /* { dg-final { scan-assembler-times "slli\.w\[^\n\]*0" 8 } } */.
