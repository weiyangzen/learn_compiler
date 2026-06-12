# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/static-interrupts.c

## Purpose
Test that interrupts aren't optimised out and that "__interrupt__" and "interrupt" can be used interchangeably. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Attributes explicitly exercised include `interrupt(1`, `interrupt__(2`, `interrupt(3`, `interrupt__(4`. Representative backend artifacts include `__interrupt_vector_`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-Os" }`.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through assembler-visible patterns such as `__interrupt_vector_` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-Os" }. Final checks: `{ dg-final { scan-assembler-times "__interrupt_vector_" 4 } }`.
