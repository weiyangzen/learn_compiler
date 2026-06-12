# Research: sources/gcc/gcc/testsuite/c-c++-common/tsan/func_entry_exit_disabled.c

## Purpose
- ThreadSanitizer-focused test covering either runtime race detection, instrumentation placement, or sanitizer-specific macro handling in GCC's common testsuite.

## Important APIs/data structures
- `Functions`: fn1, fn2, main.
- `Low-level hooks`: attributes noinline.

## Control flow
- `main` drives the test and directly calls fn1, fn2.
- `Internal flow`: `fn2` -> fn1.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "--param=tsan-instrument-func-entry-exit=0 -fdump-tree-gimple -fdump-tree-optimized"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- TSAN cases integrate with GCC's thread-sanitizer lowering and, for runtime tests, the libtsan reporting format that the `dg-output` directives regex-match.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 30 source line(s) in this file.
- `Options`: dg-options "--param=tsan-instrument-func-entry-exit=0 -fdump-tree-gimple -fdump-tree-optimized".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
