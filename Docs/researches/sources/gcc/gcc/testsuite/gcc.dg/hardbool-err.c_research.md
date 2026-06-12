# Research: sources/gcc/gcc/testsuite/gcc.dg/hardbool-err.c

## Purpose
Test of GCC's `__hardbool__` handling in `hardbool-err.c`, focusing on compile-time validation or optimized runtime trapping semantics.

## Important APIs/Data Structures
- Important data shapes: `x`, `s`, `hbbl`, `hbdbl`, `hbcplx`, `hbenum`, `hbstruct`, `hb00`, and 1 more.

## Control Flow
The file is mostly directive- and declaration-driven with little standalone procedural logic. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "" `, `dg-error "integral types" `, `dg-error "different values" `, `dg-error "is a GCC extension|different values" `, `dg-warning "changes value" "warning" { target *-*-* `, and 1 more.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "" `, `dg-error "integral types" `, `dg-error "different values" `, `dg-error "is a GCC extension|different values" `, `dg-warning "changes value" "warning" { target *-*-* `, `dg-error "invalid vector type" `.
- Size signal: 31 source line(s), 0 named function definition(s), 0 loop(s), 0 conditional(s).
