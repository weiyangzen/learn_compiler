# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/step.c

## Purpose
- ThreadSanitizer-focused test covering either runtime race detection, instrumentation placement, or sanitizer-specific macro handling in GCC's common testsuite.

## Important APIs/data structures
- `Functions`: step.
- `Low-level hooks`: attributes no_sanitize_thread.

## Control flow
- `Internal flow`: helper routines such as step encapsulate the test's local setup or validation steps.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: none beyond the default testsuite runtime and compiler front end.

## Integration points
- `DejaGnu integration`: the file is wired into testsuite verdicts through 2 dump/assembler scan(s).
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 16 source line(s) in this file.
- `Harness signals`: 2 `dg-final` scan(s).
