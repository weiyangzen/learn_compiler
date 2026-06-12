# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/attrib-2.c

## Purpose
- Test that we don't instrument functions marked with no_sanitize_undefined attribute.

## Important APIs/data structures
- `Functions`: vla_bound, si_overflow, null, retrn, bool_enum, float_zero, float_cast, float_cast2.
- `Types/data`: tagged types: A.
- `Low-level hooks`: macros bool, attributes no_sanitize_undefined, no_sanitize(("undefined".

## Control flow
- `Internal flow`: helper routines such as vla_bound, si_overflow, null, retrn, bool_enum, float_zero encapsulate the test's local setup or validation steps.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined -fsanitize=float-divide-by-zero -fsanitize=float-cast-overflow"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 dump/assembler scan(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 82 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined -fsanitize=float-divide-by-zero -fsanitize=float-cast-overflow".
- `Harness signals`: 1 `dg-final` scan(s).
