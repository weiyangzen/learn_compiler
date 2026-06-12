# Research: sources/gcc/gcc/testsuite/gcc.target/mips/umips-swp-5.c

## Purpose
This MIPS testsuite file targets peephole/store-pair optimization. The active entry points are `foo`.

## Important APIs/Data Structures
Defined functions: `foo`. Representative backend artifacts include `swp $5,2044($4)`.

## Control Flow
`foo` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "-fpeephole2 -mtune=m14k (-mmicromips)" }`. Execution coverage is gated by `{ dg-skip-if "code quality test" { *-*-* } { "-O0" } { "" } }`.

## Integration Points
The file plugs directly into the MIPS backend path for peephole/store-pair optimization. Success is judged through assembler-visible patterns such as `swp $5,2044($4)` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Options: { dg-options "-fpeephole2 -mtune=m14k (-mmicromips)" }. Guards: { dg-skip-if "code quality test" { *-*-* } { "-O0" } { "" } }. Final checks: `{ dg-final { scan-assembler "\tswp\t\\\$5,2044\\(\\\$4\\)" } }`.
