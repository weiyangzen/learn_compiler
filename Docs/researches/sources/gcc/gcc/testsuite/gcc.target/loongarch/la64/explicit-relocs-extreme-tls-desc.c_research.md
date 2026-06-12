# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/la64/explicit-relocs-extreme-tls-desc.c

## Purpose
This file is a GCC testsuite compile-only testcase named `explicit-relocs-extreme-tls-desc.c` under `sources/gcc/gcc/testsuite/gcc.target/loongarch/la64`. The harness runs it as a `compile` case through DejaGnu, and the file-local directives define the pass/fail condition. It locks down LoongArch relocation, code-model, or external call/addressing sequences, where assembler shape is the intended oracle. The visible callable surface is test. Scenario-shaping compiler options include -O2 -fPIC -mexplicit-relocs -mtls-dialect=desc -mcmodel=extreme -fno-late-combine-instructions.

## Important APIs/data structures
- Function definitions in the file: test.
- Global objects or file-scope declarations participating in the test: a.
- GCC attributes used as part of the contract: visibility("hidden", visibility("default".

## Control flow
- The source uses small wrapper functions with minimal branching so the backend pattern under test is easy to isolate in dumps or assembler output.
- Observable flow-shaping constructs in the raw source include 1 `return` site(s).
- Final validation is delegated to testsuite scans such as pcalau12i\t\\\$r4,%desc_pc_hi20\\\(\\.LANCHOR0\\\), addi.d\t\\\$r12,\\\$r0,%desc_pc_lo12\\\(\\.LANCHOR0\\\), lu32i.d\t\\\$r12,%desc64_pc_lo20\\\(\\.LANCHOR0\\\), lu52i.d\t\\\$r12,\\\$r12,%desc64_pc_hi12\\\(\\.LANCHOR0\\\), add.d\t\\\$r4,\\\$r4,\\\$r12, ld.d\t\\\$r1,\\\$r4,%desc_ld\\\(\\.LANCHOR0\\\), and 2 more, so the last phase of control flow happens in DejaGnu rather than inside the testcase itself.
- Named function entry points participating directly in this flow are test.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements none.
- Compiler-option dependencies encoded in-source: -O2 -fPIC -mexplicit-relocs -mtls-dialect=desc -mcmodel=extreme -fno-late-combine-instructions.
- Attribute parsing or semantics depend on GCC understanding: visibility("hidden", visibility("default".

## Integration points
- The file integrates with the GCC testsuite harness through DejaGnu directives embedded in comments, which turn diagnostics, dumps, or assembler fragments into pass/fail signals.
- Its strongest integration point is the backend artifact checker, especially pcalau12i\t\\\$r4,%desc_pc_hi20\\\(\\.LANCHOR0\\\), addi.d\t\\\$r12,\\\$r0,%desc_pc_lo12\\\(\\.LANCHOR0\\\), lu32i.d\t\\\$r12,%desc64_pc_lo20\\\(\\.LANCHOR0\\\), lu52i.d\t\\\$r12,\\\$r12,%desc64_pc_hi12\\\(\\.LANCHOR0\\\), add.d\t\\\$r4,\\\$r4,\\\$r12, ld.d\t\\\$r1,\\\$r4,%desc_ld\\\(\\.LANCHOR0\\\), jirl\t\\\$r1,\\\$r1,%desc_call\\\(\\.LANCHOR0\\\), add.d\t\\\$r12,\\\$r4,\\\$r2, which couples this source to LoongArch or IA-64 instruction-selection details.
- GCC attribute or pragma processing is part of the contract via visibility("hidden", visibility("default", so both parser and target-option plumbing are exercised.

## Risks
- Artifact scans validate shape more than semantics; a backend could still generate pcalau12i\t\\\$r4,%desc_pc_hi20\\\(\\.LANCHOR0\\\), addi.d\t\\\$r12,\\\$r0,%desc_pc_lo12\\\(\\.LANCHOR0\\\), lu32i.d\t\\\$r12,%desc64_pc_lo20\\\(\\.LANCHOR0\\\), lu52i.d\t\\\$r12,\\\$r12,%desc64_pc_hi12\\\(\\.LANCHOR0\\\), and 4 more while hiding unrelated correctness or performance regressions.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption issues can remain invisible if the emitted text still matches expectations.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -fPIC -mexplicit-relocs -mtls-dialect=desc -mcmodel=extreme -fno-late-combine-instructions.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "pcalau12i\t\\\$r4,%desc_pc_hi20\\\(\\.LANCHOR0\\\)" { target tls_native } } } */, /* { dg-final { scan-assembler "addi.d\t\\\$r12,\\\$r0,%desc_pc_lo12\\\(\\.LANCHOR0\\\)" { target tls_native } } } */, /* { dg-final { scan-assembler "lu32i.d\t\\\$r12,%desc64_pc_lo20\\\(\\.LANCHOR0\\\)" { target tls_native } } } */, /* { dg-final { scan-assembler "lu52i.d\t\\\$r12,\\\$r12,%desc64_pc_hi12\\\(\\.LANCHOR0\\\)" { target tls_native } } } */, /* { dg-final { scan-assembler "add.d\t\\\$r4,\\\$r4,\\\$r12" { target tls_native } } } */, /* { dg-final { scan-assembler "ld.d\t\\\$r1,\\\$r4,%desc_ld\\\(\\.LANCHOR0\\\)" { target tls_native } } } */, and 2 more.
