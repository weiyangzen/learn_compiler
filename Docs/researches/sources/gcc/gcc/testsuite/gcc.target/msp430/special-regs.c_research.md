# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/special-regs.c

## Purpose
This MSP430 testsuite file targets target backend code generation. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`.

## Control Flow
`foo` is driven by inline assembly, using explicit registers, labels, or clobbers to expose backend behavior.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks.

## Test/Build Signals
Mode: { dg-do compile }. Expected diagnostics: `register int cg1 __asm__("R2"); /* { dg-error "the register specified for 'cg1' is not general enough" }`, `register int cg2 __asm__("R3"); /* { dg-error "the register specified for 'cg2' is not general enough" }`.
