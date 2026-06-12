# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/mlarge-use-430-insn.c

## Purpose
Test to verify cases where we can use a 430 insn even in the large memory model. The active entry points are `func`.

## Important APIs/Data Structures
Defined functions: `func`. File-scope state under observation: `int foo[2]`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`func` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mlarge -O1" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" "-mcpu=430" "-msmall" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for target backend code generation. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mlarge -O1" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" "-mcpu=430" "-msmall" } { "" } }. Final checks: `{ dg-final { check-function-bodies "**" "" } }`.
