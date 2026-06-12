# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/isr-push-pop-isr-430x.c

## Purpose
This MSP430 testsuite file targets interrupt attribute handling and ISR code generation. The active entry points are `isr`.

## Important APIs/Data Structures
Defined functions: `isr`. Attributes explicitly exercised include `noinline`, `interrupt`. Representative backend artifacts include `PUSHM.*#5`, `PUSHM.*#12`.

## Control Flow
`isr` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through assembler-visible patterns such as `PUSHM.*#5`, `PUSHM.*#12` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }. Final checks: `{ dg-final { scan-assembler "PUSHM.*#5" } }`, `{ dg-final { scan-assembler-not "PUSHM.*#12" } }`.
