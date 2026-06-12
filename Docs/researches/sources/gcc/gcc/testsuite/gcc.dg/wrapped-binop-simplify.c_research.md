# Research: sources/gcc/gcc/testsuite/gcc.dg/wrapped-binop-simplify.c

## Purpose
This compile-only GCC testsuite case locks down a specific optimization or simplification decision in the middle end.

## Important APIs/Data Structures
- Named functions in the file include `v1`, `v2`, `v3`, `v4`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `v1` is a small harness helper for this file's regression scenario.
- `v2` is a small harness helper for this file's regression scenario.
- `v3` is a small harness helper for this file's regression scenario.
- `v4` is a small harness helper for this file's regression scenario.

## Control Flow
`for` loops provide repeated execution counts or widening/optimizer pressure points. Labels or computed gotos are present, so the test cares about non-structured edges as much as ordinary branching.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-do compile { target { { i?86-*-* x86_64-*-* s390*-*-* } && lp64 } } }`.
- Compiler features under test include `dump-file scanning`.

## Integration Points
- The observable integration point is a dump or assembler scan, so the contract is about middle-end or RTL shape rather than only source-level semantics.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do compile { target { { i?86-*-* x86_64-*-* s390*-*-* } && lp64 } } }`
- `{ dg-options "-O2 -fdump-tree-vrp2-details" }`
- `{ dg-final { scan-tree-dump-times "gimple_simplified to" 1 "vrp2" } }`
