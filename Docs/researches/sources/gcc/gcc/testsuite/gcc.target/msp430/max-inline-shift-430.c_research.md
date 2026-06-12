# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/max-inline-shift-430.c

## Purpose
This MSP430 testsuite file targets MSP ABI helper selection. The active entry points are `ashift`.

## Important APIs/Data Structures
Defined functions: `ashift`. File-scope state under observation: `volatile int a1, a2, a3, a4, a5, a6, a7, a8, a9, a10, a11, a12, a13, a14, a15`; `volatile long l1, l2, l3, l4, l5, l6, l7, l8, l9, l10, l11, l12, l13, l14, l15`. Builtin or runtime touchpoints: `__mspabi_slli_10`, `__mspabi_sral_5`, `__mspabi_slli_11`, `__mspabi_sral_6`. Representative backend artifacts include `__mspabi_slli_10`, `__mspabi_sral_5`, `__mspabi_slli_11`, `__mspabi_sral_6`.

## Control Flow
`ashift` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mcpu=msp430 -mmax-inline-shift=10" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430x" "-mlarge" } { "" } }`. MSP ABI helper entry points are expected from libgcc/runtime support rather than this source file.

## Integration Points
The file plugs directly into the MSP430 backend path for MSP ABI helper selection. Success is judged through assembler-visible patterns such as `__mspabi_slli_10`, `__mspabi_sral_5`, `__mspabi_slli_11` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-mcpu=msp430 -mmax-inline-shift=10" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430x" "-mlarge" } { "" } }. Final checks: `{ dg-final { scan-assembler-not "__mspabi_slli_10" } }`, `{ dg-final { scan-assembler-not "__mspabi_sral_5" } }`, `{ dg-final { scan-assembler "__mspabi_slli_11" } }`, `{ dg-final { scan-assembler "__mspabi_sral_6" } }`.
