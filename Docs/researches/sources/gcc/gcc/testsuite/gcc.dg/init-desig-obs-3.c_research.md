# Research: sources/gcc/gcc/testsuite/gcc.dg/init-desig-obs-3.c

## Purpose
Initializer-semantics regression for `init-desig-obs-3.c`, covering diagnostics or exact object initialization behavior for a specific C corner case.

## Important APIs/Data Structures
- Important data shapes: `s`.

## Control Flow
The file is mostly directive- and declaration-driven with little standalone procedural logic. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "-std=gnu99 -pedantic-errors" `, `dg-error "obsolete use of designated initializer with ':'" `, `dg-error "obsolete use of designated initializer without '='" `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "-std=gnu99 -pedantic-errors" `, `dg-error "obsolete use of designated initializer with ':'" `, `dg-error "obsolete use of designated initializer without '='" `.
- Size signal: 11 source line(s), 0 named function definition(s), 0 loop(s), 0 conditional(s).
