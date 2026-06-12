# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/sanitize-thread-macro.c

## Purpose
- Check that -fsanitize=thread options defines __SANITIZE_THREAD__ macros.

## Important APIs/data structures
- `Functions`: main.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: none beyond the default testsuite runtime and compiler front end.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- Target gating matters here; the test intentionally assumes specific sanitizer support, vector widths, `strub` availability, or optimization levels and may fail spuriously outside those conditions.

## Test/build signals
- `Mode`: `dg-do compile` with 13 source line(s) in this file.
- `Skip logic`: dg-skip-if "" { *-*-* } { "*" } { "-O0" }.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
