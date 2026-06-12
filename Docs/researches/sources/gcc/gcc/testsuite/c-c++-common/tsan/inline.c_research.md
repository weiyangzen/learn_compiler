# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/inline.c

## Purpose
- ThreadSanitizer-focused test covering either runtime race detection, instrumentation placement, or sanitizer-specific macro handling in GCC's common testsuite.

## Important APIs/data structures
- `Functions`: do_not_sanitize, sanitize_this.
- `Low-level hooks`: attributes no_sanitize("thread".

## Control flow
- `Internal flow`: `sanitize_this` -> do_not_sanitize.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=thread -c -O3 -fdump-tree-optimized"`.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 1 dump/assembler scan(s).
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 21 source line(s) in this file.
- `Options`: dg-options "-fsanitize=thread -c -O3 -fdump-tree-optimized".
- `Harness signals`: 1 `dg-final` scan(s).
