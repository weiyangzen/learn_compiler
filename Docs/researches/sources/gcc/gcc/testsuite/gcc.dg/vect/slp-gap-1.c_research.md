# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/slp-gap-1.c

## Purpose
Acts as a compile-only gapped access SLP test regression. The source is meant to drive GCC into a specific vectorizer transformation or dump message without needing to run a binary. It concentrates on packs with non-unit or gapped memory access patterns.

## Important APIs/Data Structures
- Named functions in the file are `pixel_sub_wxh`
- Key file-scope state includes `/* { dg-do compile } */ /* { dg-additional-options "-O3" } */ typedef unsigned char uint8_t;`; `typedef short int16_t;`.

## Control Flow
- The file contains 2 explicit loop construct(s). A common pattern is setup, one or more target loops that expose SLP candidates, and a final scalar verification loop guarded by `#pragma GCC novector` in executable tests.

## Dependencies
- The testcase also relies on explicit compiler flags or add-options directives such as `dg-additional-options "-O3"`.

## Integration Points
- Its main testsuite contract is with GCC vectorizer dumps: the `dg-final` directives check loop counts, SLP pack formation, permutation nodes, or lane-load/store markers after compilation.

## Risks
- Vector-length-sensitive sizing or predicates make this testcase brittle across fixed-length and variable-length back ends; a valid optimization change can alter the observed loop or pack counts.

## Test/Build Signals
- Mode is defined by `dg-do compile`.
- Primary success signals come from `dg-final` dump checks such as `dg-final { scan-tree-dump-times "\{_\[0-9\]\+, (?:0\|{ 0(?:, 0)\+ )}" 6 "vect" { target { vect64 && { vect_unpack && vect_perm } } } }`
