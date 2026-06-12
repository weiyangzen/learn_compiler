# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/fmax-fmin.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fmax-fmin.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is _fmax, __builtin_fmax, _fmaxf, __builtin_fmaxf, _fmin, __builtin_fmin, _fminf, __builtin_fminf. Scenario-shaping compiler options include -mdouble-float -fno-finite-math-only.

## Important APIs/data structures
- Function definitions in the file: _fmax, _fmaxf, _fmin, _fminf.
- Target-specific builtin or intrinsic entry points: __builtin_fmax, __builtin_fmaxf, __builtin_fmin, __builtin_fminf.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 4 `return` site(s).
- Final validation is delegated to testsuite scans such as fmin\\.s, fmin\\.d, fmax\\.s, fmax\\.d, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are _fmax, __builtin_fmax, _fmaxf, __builtin_fmaxf, _fmin, __builtin_fmin, _fminf, __builtin_fminf.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -mdouble-float -fno-finite-math-only.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially fmin\\.s, fmin\\.d, fmax\\.s, fmax\\.d, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_fmax, __builtin_fmaxf, __builtin_fmin, __builtin_fminf integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate fmin\\.s, fmin\\.d, fmax\\.s, fmax\\.d while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mdouble-float -fno-finite-math-only.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "fmin\\.s" } } */, /* { dg-final { scan-assembler "fmin\\.d" } } */, /* { dg-final { scan-assembler "fmax\\.s" } } */, /* { dg-final { scan-assembler "fmax\\.d" } } */.
