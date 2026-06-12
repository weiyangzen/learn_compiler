# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/rtx-cost-Os-f5series.c

## Purpose
Verify the MSP430 cost model is working as expected for the default ISA (msp430x) and f5series hwmult, when compiling at -Os. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. File-scope state under observation: `volatile unsigned long a`; `volatile unsigned int b`; `volatile unsigned long c`; `unsigned long res1`; `unsigned long res2`; `unsigned long res3`. Builtin or runtime touchpoints: `__mspabi_slll`, `__mspabi_mpyl_f5hw`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`foo` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-Os -mhwmult=f5series" }`. MSP ABI helper entry points are expected from libgcc/runtime support rather than this source file.

## Integration Points
The file plugs directly into the MSP430 backend path for MSP ABI helper selection. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-Os -mhwmult=f5series" }. Final checks: `{ dg-final { check-function-bodies "**" "" } }`.
