# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-vararg-1.c

## Purpose
varargs, passed as pointer to array of args. The active entry points are `test_1`.

## Important APIs/Data Structures
Defined functions: `test_1`. Representative backend artifacts include `.extern .func dcl_av (.param.u32 %[_a-z0-9]*, .param.u64 %[_a-z0-9]*);`, `.visible .func dfn_av (.param.u32 %[_a-z0-9]*, .param.u64 %[_a-z0-9]*)(?:;|[r ]+{)`.

## Control Flow
`test_1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for calling convention and varargs lowering. Success is judged through assembler-visible patterns such as `.extern .func dcl_av (.param.u32 %[_a-z0-9]*, .param.u64 %[_a-z0-9]*);`, `.visible .func dfn_av (.param.u32 %[_a-z0-9]*, .param.u64 %[_a-z0-9]*)(?:;|[r ]+{)` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func dcl_av \\(.param.u32 %\[_a-z0-9\]*, .param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".visible .func dfn_av \\(.param.u32 %\[_a-z0-9\]*, .param.u64 %\[_a-z0-9\]*\\)(?:;|\[\r\n\]+\{)" 2 } }`.
