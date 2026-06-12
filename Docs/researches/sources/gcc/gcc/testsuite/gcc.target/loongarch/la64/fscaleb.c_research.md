# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/fscaleb.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fscaleb.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is my_scalbln, __builtin_scalbln, my_scalbn, __builtin_scalbn, my_ldexp, __builtin_ldexp, my_scalblnf, __builtin_scalblnf, my_scalbnf, __builtin_scalbnf, and 3 more. Scenario-shaping compiler options include -O2 -mabi=lp64d -mdouble-float -fno-math-errno.

## Important APIs/data structures
- Function definitions in the file: my_scalbln, my_scalbn, my_ldexp, my_scalblnf, my_scalbnf, my_ldexpf, my_ldexp_long.
- Target-specific builtin or intrinsic entry points: __builtin_scalbln, __builtin_scalbn, __builtin_ldexp, __builtin_scalblnf, __builtin_scalbnf, __builtin_ldexpf.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 7 `return` site(s).
- Final validation is delegated to testsuite scans such as fscaleb\\.s, fscaleb\\.d, slli\\.w, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are my_scalbln, __builtin_scalbln, my_scalbn, __builtin_scalbn, my_ldexp, __builtin_ldexp, my_scalblnf, __builtin_scalblnf, my_scalbnf, __builtin_scalbnf, my_ldexpf, __builtin_ldexpf, and 1 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -mabi=lp64d -mdouble-float -fno-math-errno.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially fscaleb\\.s, fscaleb\\.d, slli\\.w, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_scalbln, __builtin_scalbn, __builtin_ldexp, __builtin_scalblnf, __builtin_scalbnf, __builtin_ldexpf integrate front-end declarations with target-specific builtin expansion in the backend.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate fscaleb\\.s, fscaleb\\.d, slli\\.w while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -mabi=lp64d -mdouble-float -fno-math-errno.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "fscaleb\\.s" 3 } } */, /* { dg-final { scan-assembler-times "fscaleb\\.d" 4 } } */, /* { dg-final { scan-assembler-times "slli\\.w" 1 } } */.
