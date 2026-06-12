# Research: sources/gcc/gcc/testsuite/gcc.dg/wmul-1.c

## Purpose
This compile-only GCC testsuite case locks down a specific optimization or simplification decision in the middle end. Not to fuse widening multiply with accumulate if the multiply has more than

## Important APIs/Data Structures
- Named functions in the file include `foo`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `foo` is a small harness helper for this file's regression scenario.

## Control Flow
The file is essentially a single straight-line harness with just enough branching to trigger the intended compile-time or run-time effect.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Compiler features under test include `dump-file scanning`.

## Integration Points
- The observable integration point is a dump or assembler scan, so the contract is about middle-end or RTL shape rather than only source-level semantics.

## Risks
- It is optimization-shape-sensitive: harmless scheduling, folding, or dump-format changes can invalidate the test without changing user-visible semantics.

## Test/Build Signals
- `{ dg-do compile }`
- `{ dg-options "-O2 -fdump-tree-widening_mul" }`
- `{ dg-final { scan-tree-dump-not "WIDEN_MULT_PLUS_EXPR" "widening_mul" } }`
