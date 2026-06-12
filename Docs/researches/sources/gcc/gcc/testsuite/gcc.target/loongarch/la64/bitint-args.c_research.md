# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/bitint-args.c

## Purpose
This file is a GCC testsuite compile-only testcase named `bitint-args.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile target bitint` case through DejaGnu, and the file-local directives define the pass/fail condition. It covers LoongArch `_BitInt` ABI properties such as size, alignment, or calling convention, which makes type layout and argument passing the core contract. The source leans on macro-generated coverage via CHECK_ARG. Scenario-shaping compiler options include -std=c23 -O -fno-stack-clash-protection -g.

## Important APIs/data structures
- Preprocessor-driven API surface: CHECK_ARG(2), CHECK_ARG(8), CHECK_ARG(9), CHECK_ARG(16), CHECK_ARG(19), CHECK_ARG(32), CHECK_ARG(42), CHECK_ARG(64), CHECK_ARG(65), CHECK_ARG(127), and 1 more.

## Control flow
- Much of the effective control flow is created by macro expansion, which lets one source template stamp out several closely related functions or loops for backend coverage.
- Final validation is delegated to testsuite scans such as **, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target bitint` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -std=c23 -O -fno-stack-clash-protection -g.
- Local macro definitions that shape the testcase: CHECK_ARG.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially **, which couples this source to LoongArch or IA-64 instruction-selection details.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate ** while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile target bitint`.
- In-source build options: -std=c23 -O -fno-stack-clash-protection -g.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" } } */.
