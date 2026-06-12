# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/asm-register-names-upper-case.c

## Purpose
PR target/70320 Check that an upper case "r" in register names is accepted in an asm statement clobber list. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. Representative backend artifacts include `RTL dump: (?n)clobber.*R4`, `RTL dump: (?n)clobber.*R5`, `RTL dump: (?n)clobber.*R6`, `RTL dump: (?n)clobber.*R7`.

## Control Flow
`foo` is driven by inline assembly, using explicit registers, labels, or clobbers to expose backend behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-fdump-rtl-expand" }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation. Success is judged through assembler-visible patterns such as `RTL dump: (?n)clobber.*R4`, `RTL dump: (?n)clobber.*R5`, `RTL dump: (?n)clobber.*R6`, RTL-dump matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-fdump-rtl-expand" }. Final checks: `{ dg-final { scan-rtl-dump "(?n)clobber.*R4" expand } }`, `{ dg-final { scan-rtl-dump "(?n)clobber.*R5" expand } }`, `{ dg-final { scan-rtl-dump "(?n)clobber.*R6" expand } }`, `{ dg-final { scan-rtl-dump "(?n)clobber.*R7" expand } }`, `{ dg-final { scan-rtl-dump "(?n)clobber.*R8" expand } }`, `{ dg-final { scan-rtl-dump "(?n)clobber.*R9" expand } }`, `{ dg-final { scan-rtl-dump "(?n)clobber.*R10" expand } }`, `{ dg-final { scan-rtl-dump "(?n)clobber.*R11" expand } }`.
