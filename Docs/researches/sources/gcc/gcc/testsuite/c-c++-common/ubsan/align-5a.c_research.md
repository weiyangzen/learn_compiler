# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-5a.c

## Purpose
- Check that when optimizing if we know the alignment is right and we are not doing -fsanitize=null instrumentation we don't instrument the alignment check.

## Important APIs/data structures
- `Functions`: foo.
- `Low-level hooks`: attributes noinline, noclone.

## Control flow
- `Internal flow`: helper routines such as foo encapsulate the test's local setup or validation steps.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fno-sanitize=null -fsanitize=alignment -O2"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 dump/assembler scan(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 19 source line(s) in this file.
- `Options`: dg-options "-fno-sanitize=null -fsanitize=alignment -O2".
- `Harness signals`: 1 `dg-final` scan(s).
