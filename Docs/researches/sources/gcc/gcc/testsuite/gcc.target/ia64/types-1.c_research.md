# Research: sources/gcc/gcc/testsuite/gcc.target/ia64/types-1.c

## Purpose
This file is a GCC testsuite diagnostic testcase named `types-1.c` under `sources/gcc/gcc/testsuite/gcc.target/ia64`. The harness runs it as a `compile target ia64*-hp-hpux*` case through DejaGnu, and the file-local directives define the pass/fail condition. It checks that IA-64 HP-UX builtin scalar and floating types remain distinct where required, using redeclaration conflicts instead of runtime code.

## Important APIs/data structures
- External symbols referenced or redeclared: fr1, fr2, fr3, fr4, fr5, f801, f802, f803, f804, f805, f1281, f1282, and 3 more.

## Control flow
- Control flow is intentionally trivial because the test exercises parsing and semantic validation of declarations or attributes before any meaningful code generation.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target ia64*-hp-hpux*` with effective-target requirements none.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- The IA-64 files depend on HP-UX-specific target hooks, which means they are only meaningful when the backend exposes those attribute and type extensions.

## Risks
- Diagnostic matching is usually string-based, so wording-only changes can break the test even when compiler behavior is still correct.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.
- IA-64 HP-UX coverage is target-specific and likely low-frequency in CI, which raises the risk of latent breakage surviving until a niche configuration runs the testcase.

## Test/build signals
- Primary harness mode: `dg-do compile target ia64*-hp-hpux*`.
- Expected diagnostic markers embedded in the source: extern __fpreg fr1; /* { dg-error "" } */, extern __fpreg fr2; /* { dg-error "" } */, extern __fpreg fr3; /* { dg-error "" } */, extern __fpreg fr4; /* { dg-error "" } */, extern __fpreg fr5; /* { dg-error "" } */, extern __float80 f801; /* { dg-error "" } */, and 22 more.
