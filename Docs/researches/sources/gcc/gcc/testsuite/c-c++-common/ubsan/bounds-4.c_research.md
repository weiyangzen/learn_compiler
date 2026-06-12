# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/bounds-4.c

## Purpose
- Initializers of TREE_STATICs aren't instrumented. But don't ICE on 'em.

## Important APIs/data structures
- `Functions`: main.

## Control flow
- `main` is present and the test outcome comes from its local scalar/vector operations and explicit abort checks.
- The executable path is secondary here; the decisive signal is whether GCC emits or suppresses the expected instrumentation, warning, or dump content during compilation.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-fsanitize=bounds -Wall -Wextra -Wno-array-bounds -Wno-unused"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.

## Test/build signals
- `Mode`: `dg-do compile` with 18 source line(s) in this file.
- `Options`: dg-options "-fsanitize=bounds -Wall -Wextra -Wno-array-bounds -Wno-unused".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
