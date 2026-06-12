# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/fclass-compile.c

## Purpose
This file is a GCC testsuite compile-only testcase named `fclass-compile.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It is centered on LoongArch intrinsic or builtin lowering, so the ABI-visible helper names and the exact instruction selection are the primary regression surface. The visible callable surface is test_fclass_f, test_fclass_d. Scenario-shaping compiler options include -O2 -fsignaling-nans -march=loongarch64 -mfpu=64 -mabi=lp64d.

## Important APIs/data structures
- Function definitions in the file: test_fclass_f, test_fclass_d.
- Target-specific builtin or intrinsic entry points: __builtin_isinf, __builtin_isnormal, __builtin_isfinite, __builtin_isnan.
- GCC attributes used as part of the contract: noipa.

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is delegated to testsuite scans such as fclass\\.s, fclass\\.d, fcmp, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test_fclass_f, test_fclass_d.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -fsignaling-nans -march=loongarch64 -mfpu=64 -mabi=lp64d.
- Attribute parsing or semantics depend on GCC understanding: noipa.

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially fclass\\.s, fclass\\.d, fcmp, which couples this source to LoongArch or IA-64 instruction-selection details.
- Source calls to __builtin_isinf, __builtin_isnormal, __builtin_isfinite, __builtin_isnan integrate front-end declarations with target-specific builtin expansion in the backend.
- GCC attribute or pragma processing is part of the contract via noipa, so both parser and target-option plumbing are exercised.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate fclass\\.s, fclass\\.d, fcmp while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -fsignaling-nans -march=loongarch64 -mfpu=64 -mabi=lp64d.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "fclass\\.s" 1 } } */, /* { dg-final { scan-assembler-times "fclass\\.d" 1 } } */, /* { dg-final { scan-assembler-not "fcmp" } } */.
