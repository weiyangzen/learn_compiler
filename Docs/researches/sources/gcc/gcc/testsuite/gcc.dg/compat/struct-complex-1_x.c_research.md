# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-complex-1_x.c

## Purpose
Initializes complex-containing structs and passes them to two differently typed callees to detect ABI disagreement between native complex and scalarized representations.

## Important APIs/Data Structures
Direct function bodies in this file include `struct_complex_1_x`.

## Control Flow
On x86_64 the file fills two global structs with matching logical values, then calls `foo` and `bar` using both representations. On other targets it reduces to a dummy definition.

## Dependencies
Direct includes: `struct-complex-1.h`.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails. The logical comparison is between native complex members and equivalent scalarized representations, which makes the file useful as an integration point between front-end type lowering and backend calling convention code.

## Risks
The test is target-sensitive, as shown by directives like `dg-options "-std=gnu17 -O -Wno-psabi" `.

## Test/Build Signals
Build/test directives present in the source include `dg-options "-std=gnu17 -O -Wno-psabi" `. The driver-side success path is an explicit zero exit status or zero return from `main`.
