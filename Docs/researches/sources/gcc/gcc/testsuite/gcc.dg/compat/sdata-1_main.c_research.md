# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/sdata-1_main.c

## Purpose
Runs the small-data section compatibility test and reports failure through the usual GCC testsuite exit path.

## Important APIs/Data Structures
Direct function bodies in this file include `main`.

## Control Flow
`main` is intentionally thin: it invokes `sdata_1_x`, then terminates through `exit` or a zero return.

## Dependencies
This file has no textual includes of its own.

## Integration Points
This file is the entry point for the `sdata` family inside the GCC testsuite subset and hands control to sibling implementation TUs such as `sdata-1_x.c`, `sdata-1_y.c`, `sdata-section.h`.

## Risks
Section attributes can fail in ways that only appear on specific assemblers or relocation models, so this test may only catch problems on the affected target family.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. The driver-side success path is an explicit zero exit status or zero return from `main`.
