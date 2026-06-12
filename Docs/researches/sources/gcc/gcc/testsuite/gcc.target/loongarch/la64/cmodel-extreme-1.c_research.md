# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/cmodel-extreme-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `cmodel-extreme-1.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It locks down LoongArch relocation, code-model, or external call/addressing sequences, where assembler shape is the intended oracle. The visible callable surface is test. Scenario-shaping compiler options include -march=loongarch64 -mabi=lp64d -O2 -mcmodel=extreme -mtls-dialect=trad -fno-plt -mexplicit-relocs=always -fdump-rtl-final -fPIC.

## Important APIs/data structures
- Function definitions in the file: test.
- External symbols referenced or redeclared: b.
- Global objects or file-scope declarations participating in the test: a, c, d, e, f.
- GCC attributes used as part of the contract: tls_model ("local-exec", tls_model ("initial-exec", tls_model ("local-dynamic", tls_model ("global-dynamic".

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Final validation is delegated to testsuite scans such as la_pcrel64_two_parts, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -march=loongarch64 -mabi=lp64d -O2 -mcmodel=extreme -mtls-dialect=trad -fno-plt -mexplicit-relocs=always -fdump-rtl-final -fPIC.
- Attribute parsing or semantics depend on GCC understanding: tls_model ("local-exec", tls_model ("initial-exec", tls_model ("local-dynamic", tls_model ("global-dynamic".

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially la_pcrel64_two_parts, which couples this source to LoongArch or IA-64 instruction-selection details.
- GCC attribute or pragma processing is part of the contract via tls_model ("local-exec", tls_model ("initial-exec", tls_model ("local-dynamic", tls_model ("global-dynamic", so both parser and target-option plumbing are exercised.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate la_pcrel64_two_parts while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -march=loongarch64 -mabi=lp64d -O2 -mcmodel=extreme -mtls-dialect=trad -fno-plt -mexplicit-relocs=always -fdump-rtl-final -fPIC.
- Final scan directives recorded in comments: /* { dg-final { scan-rtl-dump-times "la_pcrel64_two_parts" 6 "final" } } */.
