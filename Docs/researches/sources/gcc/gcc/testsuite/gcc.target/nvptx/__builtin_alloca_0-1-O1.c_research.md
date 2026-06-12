# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/__builtin_alloca_0-1-O1.c

## Purpose
Document what we run into for '__builtin_alloca(0)'. TODO We can't 'assemble' this -- it's invalid PTX code. See 'gcc.c-torture/execute/pr36321.c', '-O0'. The active entry points are `f`.

## Important APIs/Data Structures
Defined functions: `f`. Builtin or runtime touchpoints: `__builtin_alloca`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`f` forces automatic stack allocation and then consumes the allocated storage so the lowering remains observable.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options {-O1 -mno-soft-stack} }`, `{ dg-additional-options -save-temps }`. Execution coverage is gated by `{ dg-final { scan-assembler-not {%stack} { xfail *-*-* } } }`.

## Integration Points
The file plugs directly into the NVPTX backend path for dynamic stack allocation lowering. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options {-O1 -mno-soft-stack} }; { dg-additional-options -save-temps }. Guards: { dg-final { scan-assembler-not {%stack} { xfail *-*-* } } }. Final checks: `{ dg-final { check-function-bodies {** } {} } }`, `{ dg-final { scan-assembler-not {%stack} { xfail *-*-* } } }`.
