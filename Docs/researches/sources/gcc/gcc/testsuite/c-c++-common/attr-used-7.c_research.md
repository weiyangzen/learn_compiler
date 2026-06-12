# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-used-7.c

## Purpose
Exercises GNU attribute parsing and semantics for `attr-used-7.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- There is no substantial runtime API surface; the file mostly uses declarations or expressions to trigger compiler behavior.
- Attribute-related surface: `__attribute__`.

## Control Flow
No meaningful runtime control flow is required. The declarations at file scope are enough to drive parsing and semantic checks.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-Wall -O2" } */`.
- Target gating matters: `/* { dg-skip-if "non-ELF target" { *-*-darwin* } } */`; `/* { dg-require-effective-target label_values } */`; `/* { dg-final { scan-assembler ".data.foo,\"aw\"" { target R_flag_in_section } } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-used-7.c`, so exact source spelling and line placement are part of the contract.
- Post-compile validation inspects dumps or assembly through directives like `/* { dg-final { scan-assembler ".data.foo,\"aw\"" { target R_flag_in_section } } } */`; `/* { dg-final { scan-assembler-not ".data.foo,\"awR\"" { target R_flag_in_section } } } */`.

## Risks
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.
- Optimization level is part of the scenario, so harmless-looking scheduling or folding changes can invalidate the expected signal.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-Wall -O2" } */`.
- Dump/assembly scan signals: `/* { dg-final { scan-assembler ".data.foo,\"aw\"" { target R_flag_in_section } } } */`; `/* { dg-final { scan-assembler-not ".data.foo,\"awR\"" { target R_flag_in_section } } } */`.
- Target gating: `/* { dg-skip-if "non-ELF target" { *-*-darwin* } } */`; `/* { dg-require-effective-target label_values } */`; `/* { dg-final { scan-assembler ".data.foo,\"aw\"" { target R_flag_in_section } } } */`; `/* { dg-final { scan-assembler-not ".data.foo,\"awR\"" { target R_flag_in_section } } } */`.
