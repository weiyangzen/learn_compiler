# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/overflow-vec-1.c

## Purpose
- Check that for a vector operation, only the first element with UB is reported.

## Important APIs/data structures
- `Functions`: checkvc, checkvs, checkvi, checkvi2, foo, bar, main.
- `Low-level hooks`: macros SCHAR_MAX, SCHAR_MIN, SHRT_MAX, SHRT_MIN, INT_MAX, INT_MIN, builtins __builtin_memcmp, __builtin_abort, attributes vector_size (16, vector_size (8 * sizeof (short, vector_size (4 * sizeof (int, vector_size (16 * sizeof (int, and 1 more.

## Control flow
- `main` drives the test and directly calls checkvc, checkvs, checkvi, checkvi2, foo, bar.
- `Internal flow`: `checkvc` contains explicit fail-fast checks; `checkvs` contains explicit fail-fast checks; `checkvi` contains explicit fail-fast checks; `checkvi2` contains explicit fail-fast checks.

## Dependencies
- `Direct dependencies`: compiler options `dg-options "-Wno-psabi -fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow"`.

## Integration points
- `DejaGnu integration`: the file relies on compile/run success, warnings, or target selection rather than a large explicit output oracle.
- UBSan cases integrate with GCC's sanitizer instrumentation passes and either runtime handler text, trap lowering, or optimized tree-dump expectations.

## Risks
- Runtime checks can be brittle when backend scheduling, library formatting, or target ABI details change; many of these tests intentionally lock onto small, exact behaviors.

## Test/build signals
- `Mode`: `dg-do run` with 145 source line(s) in this file.
- `Options`: dg-options "-Wno-psabi -fsanitize=signed-integer-overflow -Wno-unused-variable -fno-sanitize-recover=signed-integer-overflow".
- `Harness signals`: success is mostly determined by compiling or running cleanly with the configured options.
