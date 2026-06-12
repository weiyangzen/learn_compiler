# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/attrib-1.c

## Purpose
- UndefinedBehaviorSanitizer regression test for PR sanitizer/58411. It keeps the reproducer small while checking the sanitizer mode enabled by the file's DejaGnu options.

## Important APIs/data structures
- `Functions`: f1, f2, f3.
- `Low-level hooks`: builtins __builtin_unreachable, attributes no_sanitize_undefined, __no_sanitize_undefined__.

## Control flow
- `Internal flow`: helper routines such as f1, f2, f3 encapsulate the test's local setup or validation steps.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=undefined -w"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 3 dump/assembler scan(s).
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 34 source line(s) in this file.
- `Options`: dg-options "-fsanitize=undefined -w".
- `Harness signals`: 3 `dg-final` scan(s).
