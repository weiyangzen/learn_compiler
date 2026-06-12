# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-none.c

## Purpose
This compile-only test verifies the special `access(none, ...)` mode. It checks that plain pointer arguments are not treated as readable/writable buffers while size-aware declarations still participate in object-size diagnostics when the caller's bound is too small.

## Important APIs/Data Structures
- ``access (none, ...)` on pointer parameters, with and without an associated size argument.`
- `Functions `fnone_pv1`, `fnone_pcv1`, and `fnone_pcv1_2` plus small callers that expect warnings or no warnings.`

## Control Flow
The `nowarn_*` helpers pass appropriately sized objects and should compile quietly. `warn_fnone_pcv1_2` deliberately passes a 3-byte array with claimed size 4, and the expected warning proves the size relation is still tracked even though the access mode is `none`.

## Dependencies
Important harness options: `dg-options "-O -Wall -ftrack-macro-expansion=0" `.

## Integration Points
It tests how the access attribute feeds the object-size warning machinery without implying actual reads or writes. The opening source comment frames the testcase as: Test to verify the handling of attribute access (none). { dg-do compile } { dg-options "-O -Wall -ftrack-macro-expansion=0" }.

## Risks
`none` is a subtle mode, so it is easy for GCC either to lose useful size information or to over-approximate it into false positives.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 1 expected warning annotation(s).
