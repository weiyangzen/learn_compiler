# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/c23-stdatomic-var-init-1.c

## Purpose
This compile-only conformance check ensures that `ATOMIC_VAR_INIT` is no longer provided in C23 mode. The entire test is a preprocessing contract check.

## Important APIs/Data Structures
- ``<stdatomic.h>` in C23 mode.`
- `A single preprocessor check for `ATOMIC_VAR_INIT`.`

## Control Flow
After including `<stdatomic.h>`, the file triggers `#error` if `ATOMIC_VAR_INIT` remains defined. Successful compilation therefore proves the macro was removed from the C23 header surface.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c23 -pedantic-errors" `.

## Integration Points
It validates the interaction between GCC's language mode and its `stdatomic.h` header implementation. The opening source comment frames the testcase as: Test ATOMIC_VAR_INIT not in C23..

## Risks
Header-mode conditionals are easy to regress when C23 support evolves. Because the file uses the preprocessor as the oracle, any accidental compatibility alias would fail the test immediately.

## Test/Build Signals
The primary harness mode is `dg-do compile `.
