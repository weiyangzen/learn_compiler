# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/attrib-3.c

## Purpose
- Test that we don't instrument functions marked with no_sanitize_undefined attribute.

## Important APIs/data structures
- `Functions`: foo, baz.
- `Low-level hooks`: attributes no_sanitize_undefined, returns_nonnull, nonnull, no_sanitize_undefined.

## Control flow
- `Internal flow`: helper routines such as foo, baz encapsulate the test's local setup or validation steps.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 dump/assembler scan(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 24 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined".
- `Harness signals`: 1 `dg-final` scan(s).
