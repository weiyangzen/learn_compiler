# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-complex-arg.c

## Purpose
Comples arg types. All these should be in 2 registers. The active entry points are `test_1`.

## Important APIs/Data Structures
Defined functions: `test_1`. Macros/constants steering the scenario include `M`. Representative backend artifacts include `.extern .func dcl_acc (.param.u32 %[_a-z0-9]*, .param.u32 %[_a-z0-9]*);`, `.extern .func dcl_acs (.param.u32 %[_a-z0-9]*, .param.u32 %[_a-z0-9]*);`, `.extern .func dcl_aci (.param.u32 %[_a-z0-9]*, .param.u32 %[_a-z0-9]*);`, `.extern .func dcl_acll (.param.u64 %[_a-z0-9]*, .param.u64 %[_a-z0-9]*);`.

## Control Flow
`test_1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for ABI parameter/return layout. Success is judged through assembler-visible patterns such as `.extern .func dcl_acc (.param.u32 %[_a-z0-9]*, .param.u32 %[_a-z0-9]*);`, `.extern .func dcl_acs (.param.u32 %[_a-z0-9]*, .param.u32 %[_a-z0-9]*);`, `.extern .func dcl_aci (.param.u32 %[_a-z0-9]*, .param.u32 %[_a-z0-9]*);` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func dcl_acc \\(.param.u32 %\[_a-z0-9\]*, .param.u32 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_acs \\(.param.u32 %\[_a-z0-9\]*, .param.u32 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_aci \\(.param.u32 %\[_a-z0-9\]*, .param.u32 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_acll \\(.param.u64 %\[_a-z0-9\]*, .param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_acf \\(.param.f32 %\[_a-z0-9\]*, .param.f32 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_acd \\(.param.f64 %\[_a-z0-9\]*, .param.f64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".visible .func dfn_acc \\(.param.u32 %\[_a-z0-9\]*, .param.u32 %\[_a-z0-9\]*\\)(?:;|\[\r\n\]+\{)" 2 } }`, `{ dg-final { scan-assembler-times ".visible .func dfn_acs \\(.param.u32 %\[_a-z0-9\]*, .param.u32 %\[_a-z0-9\]*\\)(?:;|\[\r\n\]+\{)" 2 } }`.
