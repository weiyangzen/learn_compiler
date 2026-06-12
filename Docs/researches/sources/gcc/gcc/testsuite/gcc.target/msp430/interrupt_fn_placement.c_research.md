# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/interrupt_fn_placement.c

## Purpose
This MSP430 testsuite file targets interrupt attribute handling and ISR code generation. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Attributes explicitly exercised include `interrupt (2`. Representative backend artifacts include `.either.lowtext`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mlarge -mcode-region=either -ffunction-sections" }`. Execution coverage is gated by `{ dg-skip-if "" { "*-*-*" } { "-mcpu=msp430" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through assembler-visible patterns such as `.either.lowtext` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mlarge -mcode-region=either -ffunction-sections" }. Guards: { dg-skip-if "" { "*-*-*" } { "-mcpu=msp430" } { "" } }. Final checks: `{ dg-final { scan-assembler-not "\\.either\\.lowtext" } }`.
