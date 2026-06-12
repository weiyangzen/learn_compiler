# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/isr-push-pop-isr-430.c

## Purpose
This MSP430 testsuite file targets interrupt attribute handling and ISR code generation. The active entry points are `isr`.

## Important APIs/Data Structures
Defined functions: `isr`. Attributes explicitly exercised include `noinline`, `interrupt`. Representative backend artifacts include `PUSH R11`, `PUSH R10`.

## Control Flow
`isr` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mcpu=msp430" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430x*" "-mlarge" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through assembler-visible patterns such as `PUSH R11`, `PUSH R10` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mcpu=msp430" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430x*" "-mlarge" } { "" } }. Final checks: `{ dg-final { scan-assembler "PUSH\tR11" } }`, `{ dg-final { scan-assembler-not "PUSH\tR10" } }`.
