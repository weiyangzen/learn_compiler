# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/isr-push-pop-leaf-isr-430.c

## Purpose
To check that the compiler doesn't blindly save all regs, we omit R4 and R11 from the trashing. The active entry points are `isr_leaf`.

## Important APIs/Data Structures
Defined functions: `isr_leaf`. Macros/constants steering the scenario include `TRASH_REGS_LITE`. Attributes explicitly exercised include `interrupt`. Representative backend artifacts include `PUSH R5`, `PUSH R12`, `PUSH R4`, `PUSH R11`.

## Control Flow
`isr_leaf` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mcpu=msp430" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430x*" "-mlarge" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through assembler-visible patterns such as `PUSH R5`, `PUSH R12`, `PUSH R4` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mcpu=msp430" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430x*" "-mlarge" } { "" } }. Final checks: `{ dg-final { scan-assembler "PUSH\tR5" } }`, `{ dg-final { scan-assembler "PUSH\tR12" } }`, `{ dg-final { scan-assembler-not "PUSH\tR4" } }`, `{ dg-final { scan-assembler-not "PUSH\tR11" } }`.
