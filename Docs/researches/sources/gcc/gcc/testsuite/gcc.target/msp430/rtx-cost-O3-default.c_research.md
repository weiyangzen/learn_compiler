# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/rtx-cost-O3-default.c

## Purpose
Verify the MSP430 cost model is working as expected for the default ISA (msp430x) and hwmult (none), when compiling at -O3. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. File-scope state under observation: `char arr[2]`; `char a`; `char *ptr`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`foo` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O3" }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O3" }. Final checks: `{ dg-final { check-function-bodies "**" "" } }`.
