# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-read-only-2.c

## Purpose
This regression test checks that GCC compares both the pointer position and the size-index position when merging `read_only` access attributes across redeclarations. It addresses a prior false warning bug when a size index was specified.

## Important APIs/Data Structures
- `Three redeclarations of `f` with `access (read_only, 1, N)` using different size-index arguments.`
- `One `dg-message` and two `dg-warning` expectations for mismatched positional values.`

## Control Flow
The first declaration establishes `access(read_only, 1, 5)` as the baseline. Subsequent redeclarations with size indices 3 and 4 are expected to warn about the mismatch, while the final matching declaration should be accepted.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It targets declaration-merging logic for access attributes rather than general parsing. The opening source comment frames the testcase as: PR c/93132 - bogus 'attribute((access))' warning when size-index is specified { dg-do compile } { dg-options "-Wall" }.

## Risks
Attribute-merging bugs are subtle because the compiler has to reconcile old and new metadata. Diagnostic text and note placement are part of the oracle here.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 2 expected warning annotation(s).
