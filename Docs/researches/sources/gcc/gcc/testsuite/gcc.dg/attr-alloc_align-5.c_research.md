# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_align-5.c

## Purpose
This compile-only regression test checks that conflicting `alloc_align` attributes on redeclarations are ignored with a warning rather than silently accepted.

## Important APIs/Data Structures
- `Macro `A(pos)` for `alloc_align (pos)`.`
- `Redeclaration chains for `f2_1`, `f2_2`, and `f3_1` with conflicting attribute positions.`
- `Warnings that explicitly mention the previous declaration and the ignored conflicting attribute.`

## Control Flow
The file first repeats matching declarations to establish the accepted baseline, then introduces redeclarations whose `alloc_align` position disagrees with the original declaration. The harness expects a note pointing to the previous declaration and a warning describing the conflict.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It exercises declaration-merging logic for allocator-alignment metadata. The opening source comment frames the testcase as: PR c/78666 - conflicting attribute alloc_size accepted { dg-do compile } { dg-options "-Wall" }.

## Risks
Conflicting attribute reconciliation is easy to get wrong because GCC must decide whether to merge, ignore, or override. This file ensures the current policy remains visible.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 4 expected warning annotation(s).
