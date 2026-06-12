# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-2.c

## Purpose
- Limit this to known non-strict alignment targets.

## Important APIs/data structures
- `Functions`: f1, f2, f3, f4, main.
- `Types/data`: tagged types: S, T, U, V.
- `Low-level hooks`: builtins __builtin_abort, attributes packed, noinline, noclone.

## Control flow
- `main` drives the test and directly calls f1, f2, f3, f4.
- `Internal flow`: helper routines such as f1, f2, f3, f4 encapsulate the test's local setup or validation steps.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=alignment -Wno-address-of-packed-member"`.

## Integration points
- `Include graph`: reused by sources/gcc/gcc/testsuite/c-c++-common/ubsan/align-4.c, so edits here fan out across multiple translation units in this work item.
- `DejaGnu integration`: the file is wired into testsuite verdicts through 8 expected runtime output pattern(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.

## Test/build signals
- `Mode`: `dg-do run` with 57 source line(s) in this file.
- `Options`: dg-options "-fsanitize=alignment -Wno-address-of-packed-member".
- `Harness signals`: 8 `dg-output` expectation(s).
