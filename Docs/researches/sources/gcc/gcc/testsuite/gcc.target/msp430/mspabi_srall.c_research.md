# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/mspabi_srall.c

## Purpose
This MSP430 testsuite file targets MSP ABI helper selection. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. Builtin or runtime touchpoints: `__mspabi_srall`. Representative backend artifacts include `ashrdi3`, `__mspabi_srall`.

## Control Flow
`foo` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
MSP ABI helper entry points are expected from libgcc/runtime support rather than this source file.

## Integration Points
The file plugs directly into the MSP430 backend path for MSP ABI helper selection. Success is judged through assembler-visible patterns such as `ashrdi3`, `__mspabi_srall` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Final checks: `{ dg-final { scan-assembler-not "ashrdi3" } }`, `{ dg-final { scan-assembler "__mspabi_srall" } }`.
