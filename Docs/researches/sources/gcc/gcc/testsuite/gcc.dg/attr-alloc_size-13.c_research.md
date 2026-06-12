# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-13.c

## Purpose
This compile-only regression test checks how GCC merges `alloc_size` across repeated declarations and typedefs. Conflicting later attributes must be ignored with a warning rather than silently replacing the original contract.

## Important APIs/Data Structures
- `Macro `A(...)` for `alloc_size` on ordinary functions and typedefs.`
- `Redeclaration chains that repeat matching attributes or introduce conflicting single-parameter and two-parameter forms.`
- `Warnings explicitly state that the later conflicting attribute is ignored.`

## Control Flow
The file first establishes a baseline declaration, then redeclares the same name with conflicting `alloc_size` arguments such as `(2)` versus `(1)` or `(1, 2)` versus `(1)`. A similar pattern is repeated for a function typedef.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It exercises declaration-merging and canonicalization of `alloc_size` metadata. The opening source comment frames the testcase as: PR c/78666 - conflicting attribute alloc_size accepted { dg-do compile } { dg-options "-Wall" }.

## Risks
Conflicting attribute reconciliation is easy to mishandle because GCC has to preserve the original contract while still explaining why the new one was ignored.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 7 expected warning annotation(s).
