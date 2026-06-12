# Research: sources/gcc/gcc/testsuite/gcc.dg/init-bad-4.c

## Purpose
Initializer-semantics regression for `init-bad-4.c`, covering diagnostics or exact object initialization behavior for a specific C corner case.

## Important APIs/Data Structures
- Important data shapes: `A`.

## Control Flow
The file is mostly directive- and declaration-driven with little standalone procedural logic. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-error "no members|extra brace|near|undeclared|constant|compound|excess" `.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-error "no members|extra brace|near|undeclared|constant|compound|excess" `.
- Size signal: 5 source line(s), 0 named function definition(s), 0 loop(s), 0 conditional(s).
