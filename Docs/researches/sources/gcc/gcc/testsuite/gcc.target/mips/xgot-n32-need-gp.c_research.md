# Research: sources/gcc/gcc/testsuite/gcc.target/mips/xgot-n32-need-gp.c

## Purpose
We cannot skip store and load gp if there is stub function call. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. Representative backend artifacts include `sd $28,`, `ld $28,`.

## Control Flow
`foo` is a compact helper whose return expression is itself the code-generation pattern under test.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-mips64r2 -mxgot -mabi=n32 -fPIC" }`.

## Integration Points
The file plugs directly into the MIPS backend path for PIC/xgot gp save-restore handling. Success is judged through assembler-visible patterns such as `sd $28,`, `ld $28,` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Options: { dg-options "-mips64r2 -mxgot -mabi=n32 -fPIC" }. Final checks: `{ dg-final { scan-assembler "\tsd\t\\\$28," } }`, `{ dg-final { scan-assembler "\tld\t\\\$28," } }`.
