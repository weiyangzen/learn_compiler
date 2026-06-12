# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/emulate-slli.c

## Purpose
Ensure that HImode shifts with source operand in memory are emulated with a rotate instructions. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. File-scope state under observation: `int a`; `int b`. Representative backend artifacts include `mspabi_slli`, `RLAM.W #4`, `RPT #5 { RLAX.W`.

## Control Flow
`foo` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-Os" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for shift expansion heuristics. Success is judged through assembler-visible patterns such as `mspabi_slli`, `RLAM.W #4`, `RPT #5 { RLAX.W` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-Os" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" } { "" } }. Final checks: `{ dg-final { scan-assembler-not "mspabi_slli" } }`, `{ dg-final { scan-assembler "RLAM.W\t#4" } }`, `{ dg-final { scan-assembler "RPT\t#5 \{ RLAX.W" } }`.
