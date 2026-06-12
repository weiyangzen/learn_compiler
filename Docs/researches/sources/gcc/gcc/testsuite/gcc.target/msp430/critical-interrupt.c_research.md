# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/critical-interrupt.c

## Purpose
This MSP430 testsuite file targets interrupt attribute handling and ISR code generation. The active entry points are `fn1`.

## Important APIs/Data Structures
Defined functions: `fn1`. Attributes explicitly exercised include `interrupt`, `critical`. Representative backend artifacts include `attributes.*critical`.

## Control Flow
`fn1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through assembler-visible patterns such as `attributes.*critical`, diagnostic matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Negative tests are sensitive to exact diagnostic wording and parser range checks.

## Test/Build Signals
Mode: { dg-do compile }. Final checks: `{ dg-final { scan-assembler-not "attributes.*critical" } }`. Expected diagnostics: `{ /* { dg-warning "critical attribute has no effect on interrupt functions" }`.
