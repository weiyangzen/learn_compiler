# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/430x-insns.c

## Purpose
The purpose of this test is to check that all insn patters in msp430.md which use the "Yx" constraint work as expected. So when both of the operands are in lower memory, a 430 instruction is generated, and when at least one of the operands might be in upper memory, a 430X instruction is generated. We do not need to extensively test the situation where one of the operands in an insn is not a mem (i.e. it is a register or immediate). A single test will verify that the constraint correctly assumes that a reg or immediate does not itself require a 430X instruction. The active entry points are `register_operand`.

## Important APIs/Data Structures
Defined functions: `register_operand`. Important types or tagged objects: `qi`, `hi`, `psi`, `si`. File-scope state under observation: `qi ATTR_EITHER eqi1, eqi2, eqi3, eqi4, eqi5, eqi6`; `hi ATTR_EITHER ehi1, ehi2, ehi3, ehi4, ehi5, ehi6`; `psi ATTR_EITHER epsi1, epsi2, epsi3, epsi4, epsi5, epsi6`; `si ATTR_EITHER esi1, esi2, esi3, esi4, esi5, esi6`; `qi ATTR_LOWER lqi1, lqi2, lqi3, lqi4, lqi5, lqi6`; `hi ATTR_LOWER lhi1, lhi2, lhi3, lhi4, lhi5, lhi6`. Macros/constants steering the scenario include `ATTR_EITHER`, `ATTR_LOWER`, `USE_MODE`, `USE_MODE_N`, `E_VAR`, `L_VAR`, `VAR`, `REG_VAR`. Attributes explicitly exercised include `either`, `lower`, `persistent`, `noinit`, `section(".data.foo"`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`register_operand` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-O1 -mlarge" }`. Execution coverage is gated by `{ dg-skip-if "" { *-*-* } { "-mcpu=msp430" "-mcpu=430" "-msmall" } { "" } }`.

## Integration Points
The file plugs directly into the MSP430 backend path for memory region and section-attribute handling. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options "-O1 -mlarge" }. Guards: { dg-skip-if "" { *-*-* } { "-mcpu=msp430" "-mcpu=430" "-msmall" } { "" } }. Final checks: `{ dg-final { check-function-bodies "**" "" } }`.
