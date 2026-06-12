# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/ftint-no-inexact.c

## Purpose
This file is a GCC testsuite compile-only testcase named `ftint-no-inexact.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is my_lrint, __builtin_lrint, my_lrintf, __builtin_lrintf, my_lfloor, __builtin_lfloor, my_lfloorf, __builtin_lfloorf, my_lceil, __builtin_lceil, and 2 more. Scenario-shaping compiler options include -mabi=lp64d -mdouble-float -fno-math-errno -fno-fp-int-builtin-inexact.

## Important APIs/data structures
- Function definitions in the file: my_lrint, my_lrintf, my_lfloor, my_lfloorf, my_lceil, my_lceilf.
- Target-specific builtin or intrinsic entry points: __builtin_lrint, __builtin_lrintf, __builtin_lfloor, __builtin_lfloorf, __builtin_lceil, __builtin_lceilf.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 6 `return` site(s).
- Final validation is delegated to testsuite scans such as ftint\\.l\\.s, ftint\\.l\\.d, ftintrm\\.l\\.s, ftintrm\\.l\\.d, ftintrp\\.l\\.s, ftintrp\\.l\\.d, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are my_lrint, __builtin_lrint, my_lrintf, __builtin_lrintf, my_lfloor, __builtin_lfloor, my_lfloorf, __builtin_lfloorf, my_lceil, __builtin_lceil, my_lceilf, __builtin_lceilf.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -mabi=lp64d -mdouble-float -fno-math-errno -fno-fp-int-builtin-inexact.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially ftint\\.l\\.s, ftint\\.l\\.d, ftintrm\\.l\\.s, ftintrm\\.l\\.d, ftintrp\\.l\\.s, ftintrp\\.l\\.d, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_lrint, __builtin_lrintf, __builtin_lfloor, __builtin_lfloorf, __builtin_lceil, __builtin_lceilf integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate ftint\\.l\\.s, ftint\\.l\\.d, ftintrm\\.l\\.s, ftintrm\\.l\\.d, and 2 more while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mabi=lp64d -mdouble-float -fno-math-errno -fno-fp-int-builtin-inexact.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "ftint\\.l\\.s" } } */, /* { dg-final { scan-assembler "ftint\\.l\\.d" } } */, /* { dg-final { scan-assembler-not "ftintrm\\.l\\.s" } } */, /* { dg-final { scan-assembler-not "ftintrm\\.l\\.d" } } */, /* { dg-final { scan-assembler-not "ftintrp\\.l\\.s" } } */, /* { dg-final { scan-assembler-not "ftintrp\\.l\\.d" } } */.
