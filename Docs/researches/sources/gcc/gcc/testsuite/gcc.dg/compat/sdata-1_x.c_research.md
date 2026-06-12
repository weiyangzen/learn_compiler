# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/sdata-1_x.c

## Purpose
Exercises direct access and address-taking on an `.sdata` object to ensure both compilers agree on section-qualified symbol handling.

## Important APIs/Data Structures
Locally defined aggregate types include `s`. Direct function bodies in this file include `xaddr`, `yaddr`, `sdata_1_x`.

## Control Flow
The test writes through the shared object, takes addresses of both the scalar field and array elements, and immediately rereads them through helper functions. Any relocation or section mismatch aborts the test.

## Dependencies
Direct includes: `sdata-section.h`.

## Integration Points
It is one side of a split translation-unit test: the sibling TU supplies the opposite side of the ABI boundary, while the `_main` driver decides whether the family passes or fails.

## Risks
Section attributes can fail in ways that only appear on specific assemblers or relocation models, so this test may only catch problems on the affected target family.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build. Runtime success is signaled by completing without `abort` and, for debug-enabled runs, without incrementing the shared failure state.
