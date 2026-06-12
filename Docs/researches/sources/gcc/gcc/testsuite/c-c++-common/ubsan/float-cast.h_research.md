# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast.h

## Purpose
- Shared macro header for float-cast-overflow tests. It defines integer boundary constants and helper assignment macros that let multiple UBSan test files probe conversions around representable limits.

## Important APIs/data structures
- `Functions`: no local function bodies; the file acts as a data/header fragment or a directive-only wrapper.
- `Low-level hooks`: macros INT128_MAX, INT128_MIN, UINT128_MAX, CHECK_BOUNDARY, CHECK_NONNUMBERS.

## Control flow
- No standalone runtime control flow is defined here; the file primarily contributes declarations, tables, or compile-time directives.
- The real execution path is reached when scoped dependents include this file, notably sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-1.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-2.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-3.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-4.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-5.c, and 1 more.

## Dependencies
- `Direct dependencies`: none beyond the default testsuite runtime and compiler front end.

## Integration points
- `Include graph`: reused by sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-1.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-2.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-3.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-4.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-5.c, sources/gcc/gcc/testsuite/c-c++-common/ubsan/float-cast-overflow-6.c, so edits here fan out across multiple translation units in this work item.
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Compile-only expectations are sensitive to internal pass names, emitted helper symbols, and diagnostic wording; backend or optimizer refactors can invalidate the oracle without changing language semantics.
- The file is tightly coupled to neighboring fragments through `#include` composition, so renaming macros or changing table/type contracts can break multiple generated translation units at once.

## Test/build signals
- `Mode`: `dg-do unspecified` with 40 source line(s) in this file.
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
