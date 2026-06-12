# Research: sources/gcc/gcc/testsuite/g++.dg/compat/struct-layout-1.h

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `struct-layout` testcase family and is exercised as a support-unit coverage unit rather than as production library code. Its primary role is to define shared declarations, fixtures, or helper behavior consumed by neighboring tests.

## Important APIs/data structures
- Declared routine surface: __attribute__, fn0, fn5, int.
- Key types and data carriers: Info, E0, E1, E2, E3, E4, and 82 more.
- Preprocessor fixtures: v16sf, u16sf, FLDS_MAX, FAIL, __attribute__, atal, and 45 more.
- Attributes or standard attributes exercised: __vector_size__ (8, __vector_size__ (16, aligned, packed, aligned, packed, packed, aligned, and 19 more.

## Control flow
This file has no standalone entry point; control flow is injected by whichever neighboring testcase includes or compiles it. Visible control constructs include 4 if.

## Dependencies
Direct includes: <limits.h>, <stdarg.h>, <stdbool.h>, <stdlib.h>, <stdio.h>, <string.h>, and 2 more. Forward or external APIs referenced in this file: __attribute__, fn0, fn5, int. Library/runtime calls visible in the source: printf.

## Integration points
Integration is primarily by inclusion from sibling tests in `sources/gcc/gcc/testsuite/g++.dg/compat` or by matching declarations expected by generated companion sources.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 502 source lines.
