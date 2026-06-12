# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/tls-gd-noplt.c

## Purpose
This file is a GCC testsuite compile-only testcase named `tls-gd-noplt.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It locks down LoongArch relocation, code-model, or external call/addressing sequences, where assembler shape is the intended oracle. The visible callable surface is test. Scenario-shaping compiler options include -O0 -fno-plt -mcmodel=normal -mtls-dialect=trad -mexplicit-relocs -fPIC.

## Important APIs/data structures
- Function definitions in the file: test.
- Global objects or file-scope declarations participating in the test: a.
- GCC attributes used as part of the contract: tls_model ("global-dynamic".

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Final validation is delegated to testsuite scans such as pcalau12i\t.*%got_pc_hi20\\(__tls_get_addr\\)\n\tld\.d.*%got_pc_lo12\\(__tls_get_addr\\), so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O0 -fno-plt -mcmodel=normal -mtls-dialect=trad -mexplicit-relocs -fPIC.
- Attribute parsing or semantics depend on GCC understanding: tls_model ("global-dynamic".

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially pcalau12i\t.*%got_pc_hi20\\(__tls_get_addr\\)\n\tld\.d.*%got_pc_lo12\\(__tls_get_addr\\), which couples this source to LoongArch or IA-64 instruction-selection details.
- GCC attribute or pragma processing is part of the contract via tls_model ("global-dynamic", so both parser and target-option plumbing are exercised.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate pcalau12i\t.*%got_pc_hi20\\(__tls_get_addr\\)\n\tld\.d.*%got_pc_lo12\\(__tls_get_addr\\) while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O0 -fno-plt -mcmodel=normal -mtls-dialect=trad -mexplicit-relocs -fPIC.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "pcalau12i\t.*%got_pc_hi20\\(__tls_get_addr\\)\n\tld\.d.*%got_pc_lo12\\(__tls_get_addr\\)" { target tls_native } } } */.
