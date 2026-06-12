# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/__builtin_frame_address_0-1.c

## Purpose
Document what we do for '__builtin_frame_address(0)'. TODO We can't 'assemble' this -- it's invalid PTX code. The active entry points are `f`.

## Important APIs/Data Structures
Defined functions: `f`. Builtin or runtime touchpoints: `__builtin_frame_address`. Representative backend artifacts include `embedded check-function-bodies patterns`.

## Control Flow
`f` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options -O3 }`, `{ dg-additional-options -save-temps }`. Execution coverage is gated by `{ dg-final { scan-assembler-not {%frame} { xfail *-*-* } } }`.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through assembler-visible patterns such as `embedded check-function-bodies patterns`, annotated function-body matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-options -O3 }; { dg-additional-options -save-temps }. Guards: { dg-final { scan-assembler-not {%frame} { xfail *-*-* } } }. Final checks: `{ dg-final { check-function-bodies {** } {} } }`, `{ dg-final { scan-assembler-not {%frame} { xfail *-*-* } } }`.
