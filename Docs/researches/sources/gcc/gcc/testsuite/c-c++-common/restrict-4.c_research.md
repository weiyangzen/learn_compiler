# Research: sources/gcc/gcc/testsuite/c-c++-common/restrict-4.c

## Purpose
Alias-analysis and semantics test for `restrict`. The source checks whether GCC preserves the language rules around restricted pointers and whether warnings or optimizations rely on those assumptions correctly.

## Important APIs/Data Structures
- Global data/symbols: `n`, `p`, `i`
- Types and data structures: `struct Foo`

## Control Flow
- The translation unit is mostly declarative. Control is driven by preprocessing directives and compiler expectations rather than a long runtime path.
- Validation relies on dump/assembly pattern matching.

## Dependencies
- The file is largely self-contained and does not require external headers beyond compiler-provided builtins and predefined macros.

## Integration Points
- Primary integration point: the GCC DejaGnu testsuite harness interprets the `dg-*` comments and decides whether this source is compiled, run, or inspected through dumps/diagnostics.
- This file is part of the `restrict` family in the assignment, so its behavior is meant to be read alongside 2 sibling case(s) that exercise nearby variants of the same bug or feature.

## Risks
- The test is intentionally narrow, so any change in parser wording, optimization canonicalization, or target defaults can make it fail even when the underlying behavior is still mostly correct.

## Test/Build Signals
DejaGnu directives observed:
- `{ dg-do compile }`
- `{ dg-options "-O2 -fdump-tree-lim2-details" }`
- `{ dg-final { scan-tree-dump "Executing store motion" "lim2" } }`
- The file contains `dg-final` checks, so success depends on post-compilation dump or assembly inspection in addition to compilation.
- This is compile-only coverage; pass/fail is determined without executing a produced binary.
