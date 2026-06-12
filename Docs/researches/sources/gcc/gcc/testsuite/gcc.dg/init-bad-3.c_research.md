# Research: sources/gcc/gcc/testsuite/gcc.dg/init-bad-3.c

## Purpose
Initializer-semantics regression for `init-bad-3.c`, covering diagnostics or exact object initialization behavior for a specific C corner case.

## Important APIs/Data Structures
- Important data shapes: `s`.

## Control Flow
The file is mostly directive- and declaration-driven with little standalone procedural logic. It uses 3 loop construct(s) to build a minimal reproducer. Success is decided by compilation diagnostics, dump scanning, or runtime exit status through the `dg-*` directives.

## Dependencies
- The file also depends on the GCC testsuite harness interpreting `dg-*` directives in comments as compile/run expectations.

## Integration Points
- DejaGnu integration is explicit through directives such as `dg-do compile `, `dg-options "-std=gnu99 -pedantic-errors" `, `dg-error "function 'g' is initialized like a variable" `, `dg-error "parameter 'a' is initialized" `, `dg-error "variable 'x' has initializer but incomplete type" `, `dg-message "excess elements|near init" "near" { target *-*-* `, and 6 more.
- Integration point is the normal GCC testsuite compile/run path, often with backend-, sanitizer-, or optimization-pass-specific flags attached via directives.

## Risks
- Portability risk is explicit: target gating, skip/xfail rules, or effective-target requirements mean the test only makes sense under certain architectures or runtime capabilities.
- The reproducer is intentionally small, so even minor frontend or optimizer behavior changes can flip it from diagnostic-only coverage into false positive/negative territory.

## Test/Build Signals
- Harness directives found: `dg-do compile `, `dg-options "-std=gnu99 -pedantic-errors" `, `dg-error "function 'g' is initialized like a variable" `, `dg-error "parameter 'a' is initialized" `, `dg-error "variable 'x' has initializer but incomplete type" `, `dg-message "excess elements|near init" "near" { target *-*-* `, `dg-error "storage size" "size" { target *-*-* `, `dg-error "initializer-string for array of 'char' is too long" `, `dg-error "excess elements in 'char.1.' initializer" `, `dg-message "near init" "near" { target *-*-* `, and 2 more.
- Size signal: 33 source line(s), 0 named function definition(s), 3 loop(s), 0 conditional(s).
