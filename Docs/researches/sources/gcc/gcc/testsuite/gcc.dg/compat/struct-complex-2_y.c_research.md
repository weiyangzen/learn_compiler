# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/struct-complex-2_y.c

## Purpose
Implements the callees that validate each complex-containing struct argument and abort on any field mismatch.

## Important APIs/Data Structures
Direct function bodies in this file include `bar`, `foo`.

## Control Flow
Each callee validates every field and aborts immediately on mismatch. On non-x86_64 targets the file compiles to a dummy symbol because the regression only targets that ABI.

## Dependencies
Direct includes: `stdlib.h`, `struct-complex-2.h`.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails. The logical comparison is between native complex members and equivalent scalarized representations, which makes the file useful as an integration point between front-end type lowering and backend calling convention code.

## Risks
The test is target-sensitive, as shown by directives like `dg-options "-O -Wno-psabi" `.

## Test/Build Signals
Build/test directives present in the source include `dg-options "-O -Wno-psabi" `. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state.
