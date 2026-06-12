# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/target-attr-bad-07.c

## Purpose
Covers negative parsing and validation paths for the RISC-V `target(...)` function attribute. Each file injects one malformed, duplicated, or unsupported clause and expects the front end to diagnose it directly at the annotated declaration.

## Important APIs/Data Structures
- Test entry points: `foo, bar`.
- Function target attributes under test: `arch=+zbb_zba`.

## Control Flow
The control flow is intentionally minimal so backend behavior is easy to attribute. Across the visible code there are 0 loop construct(s), 0 conditional(s), 0 switch statement(s), and 0 ternary expression(s); most files rely on straight-line wrappers or one small branch to trigger a specific instruction-selection path.

## Dependencies
- Compiler options under test: `-march=rv64gc -O2 -mabi=lp64`.
- Harness mode and gating: `/* { dg-do compile } */, /* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } } */`.
- Attribute parser dependency: `arch=+zbb_zba`.

## Integration Points
The file integrates with the GCC DejaGnu testsuite rather than with application code. The observable contract is a front-end diagnostic, captured by `long foo(long a, long b) __attribute__((target("arch=+zbb_zba"))); /* { dg-error "extension 'zbb_zba' starts with 'z' but is unsupported standard extension" } */`. That puts the file on the boundary between attribute parsing, option canonicalization, and final instruction selection.

## Risks
- The test is sensitive to backend instruction-selection changes; valid refactors can still break fixed mnemonic or count-based scans.
- Diagnostic wording is part of the test contract here, so parser or validation improvements can require synchronized expectation updates.
- These files sit at the interaction of TU-wide flags and per-function overrides, so changes in option precedence can alter both assembly and diagnostics.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } } */`
- `/* { dg-options "-march=rv64gc -O2 -mabi=lp64" } */`
- `long foo(long a, long b) __attribute__((target("arch=+zbb_zba"))); /* { dg-error "extension 'zbb_zba' starts with 'z' but is unsupported standard extension" } */`
