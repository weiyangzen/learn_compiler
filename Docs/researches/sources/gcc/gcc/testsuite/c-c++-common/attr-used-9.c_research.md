# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-used-9.c

## Purpose
Exercises GNU attribute parsing and semantics for `attr-used-9.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `free_slotinfo`, `free_mem`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct dtv_slotinfo_list`.
- File-scope state worth noticing: `};`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-Wall -Wno-infinite-recursion -O2" } */`.
- Target gating matters: `/* { dg-skip-if "non-ELF target" { *-*-darwin* } } */`; `/* { dg-require-effective-target label_values } */`; `/* { dg-warning "defined but not used" "" { target *-*-* } .-1 } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-used-9.c`, so exact source spelling and line placement are part of the contract.
- Post-compile validation inspects dumps or assembly through directives like `/* { dg-final { scan-assembler-not "__libc_freeres_fn\n" } } */`; `/* { dg-final { scan-assembler "__libc_freeres_fn,\"ax\"" { target R_flag_in_section } } } */`; `/* { dg-final { scan-assembler-not "__libc_freeres_fn,\"axR\"" { target R_flag_in_section } } } */`.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `/* { dg-warning "defined but not used" "" { target *-*-* } .-1 } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.
- Optimization level is part of the scenario, so harmless-looking scheduling or folding changes can invalidate the expected signal.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-Wall -Wno-infinite-recursion -O2" } */`.
- Diagnostic expectations: `/* { dg-warning "defined but not used" "" { target *-*-* } .-1 } */`.
- Dump/assembly scan signals: `/* { dg-final { scan-assembler-not "__libc_freeres_fn\n" } } */`; `/* { dg-final { scan-assembler "__libc_freeres_fn,\"ax\"" { target R_flag_in_section } } } */`; `/* { dg-final { scan-assembler-not "__libc_freeres_fn,\"axR\"" { target R_flag_in_section } } } */`.
- Target gating: `/* { dg-skip-if "non-ELF target" { *-*-darwin* } } */`; `/* { dg-require-effective-target label_values } */`; `/* { dg-warning "defined but not used" "" { target *-*-* } .-1 } */`; `/* { dg-final { scan-assembler "__libc_freeres_fn,\"ax\"" { target R_flag_in_section } } } */`.
