# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/func-call-medium-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `func-call-medium-1.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It locks down LoongArch relocation, code-model, or external call/addressing sequences, where assembler shape is the intended oracle. The visible callable surface is g, f, l, test, test1, test2, test3. Scenario-shaping compiler options include -mabi=lp64d -O0 -fpic -fplt -mno-explicit-relocs -mtls-dialect=trad -mcmodel=medium.

## Important APIs/data structures
- Function definitions in the file: f, l, test, test1, test2, test3.
- External symbols referenced or redeclared: g.
- Global objects or file-scope declarations participating in the test: a.
- GCC attributes used as part of the contract: tls_model ("global-dynamic".

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Final validation is delegated to testsuite scans such as test:.*la\.global\t.*g\n\tjirl, test1:.*la\.global\t.*f\n\tjirl, test2:.*la\.local\t.*l\n\tjirl, test3:.*la\.global\t.*\_\_tls\_get\_addr, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are g, f, l, test, test1, test2, test3.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -mabi=lp64d -O0 -fpic -fplt -mno-explicit-relocs -mtls-dialect=trad -mcmodel=medium.
- Attribute parsing or semantics depend on GCC understanding: tls_model ("global-dynamic".

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially test:.*la\.global\t.*g\n\tjirl, test1:.*la\.global\t.*f\n\tjirl, test2:.*la\.local\t.*l\n\tjirl, test3:.*la\.global\t.*\_\_tls\_get\_addr, which couples this source to LoongArch or IA-64 instruction-selection details.
- GCC attribute or pragma processing is part of the contract via tls_model ("global-dynamic", so both parser and target-option plumbing are exercised.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate test:.*la\.global\t.*g\n\tjirl, test1:.*la\.global\t.*f\n\tjirl, test2:.*la\.local\t.*l\n\tjirl, test3:.*la\.global\t.*\_\_tls\_get\_addr while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mabi=lp64d -O0 -fpic -fplt -mno-explicit-relocs -mtls-dialect=trad -mcmodel=medium.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "test:.*la\.global\t.*g\n\tjirl" } } */, /* { dg-final { scan-assembler "test1:.*la\.global\t.*f\n\tjirl" } } */, /* { dg-final { scan-assembler "test2:.*la\.local\t.*l\n\tjirl" } } */, /* { dg-final { scan-assembler "test3:.*la\.global\t.*\_\_tls\_get\_addr" { target tls_native } } } */.
