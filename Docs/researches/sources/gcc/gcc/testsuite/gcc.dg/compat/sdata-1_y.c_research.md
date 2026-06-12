# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/sdata-1_y.c

## Purpose
Defines the shared `.sdata` object that the caller TU reads, writes, and takes addresses of.

## Important APIs/Data Structures
Locally defined aggregate types include `s`.

## Control Flow
The TU contributes the single definition of `small_struct`; all interesting control flow happens in the sibling x-side TU.

## Dependencies
Direct includes: `sdata-section.h`.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Section attributes can fail in ways that only appear on specific assemblers or relocation models, so this test may only catch problems on the affected target family.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
