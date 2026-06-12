# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-knr-ret.c

## Purpose
K+R returns. as for ANSI . The active entry points are `test_1`.

## Important APIs/Data Structures
Defined functions: `test_1`. Representative backend artifacts include `.extern .func dcl_rv;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rc;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rs;`, `.extern .func (.param.u32 %[_a-z]*) dcl_ri;`.

## Control Flow
`test_1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through assembler-visible patterns such as `.extern .func dcl_rv;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rc;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rs;` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func dcl_rv;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_rc;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_rs;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_ri;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u64 %\[_a-z\]*\\) dcl_rll;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.f32 %\[_a-z\]*\\) dcl_rf;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.f64 %\[_a-z\]*\\) dcl_rd;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u64 %\[_a-z\]*\\) dcl_rp;" 1 } }`.
