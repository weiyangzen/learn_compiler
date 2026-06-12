# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/movsf.c

## Purpose
This file is a GCC testsuite compile-only testcase named `movsf.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is __powisf2. Scenario-shaping compiler options include -mabi=lp64s.

## Important APIs/data structures
- Function definitions in the file: __powisf2.
- Target-specific builtin or intrinsic entry points: __powisf2.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 1 `while` loop(s), 1 `if` condition(s), 1 `return` site(s).
- Named function entry points participating directly in this flow are __powisf2.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -mabi=lp64s.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Source calls to __powisf2 integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mabi=lp64s.
- The main success signal is successful compilation or execution under the requested target/options, with little extra post-processing in the harness.
