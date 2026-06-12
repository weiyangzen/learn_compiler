# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-knr-arg.c

## Purpose
K+R args. as for ANSI except float promotes to double. The active entry points are `test_1`.

## Important APIs/Data Structures
Defined functions: `test_1`. File-scope state under observation: `char c`; `short s`; `int i`; `long long ll`; `float f`; `double d`. Representative backend artifacts include `.extern .func dcl_av;`, `.extern .func dcl_ac (.param.u32 %[_a-z0-9]*);`, `.extern .func dcl_as (.param.u32 %[_a-z0-9]*);`, `.extern .func dcl_ai (.param.u32 %[_a-z0-9]*);`.

## Control Flow
`test_1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for ABI parameter/return layout. Success is judged through assembler-visible patterns such as `.extern .func dcl_av;`, `.extern .func dcl_ac (.param.u32 %[_a-z0-9]*);`, `.extern .func dcl_as (.param.u32 %[_a-z0-9]*);` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func dcl_av;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_ac \\(.param.u32 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_as \\(.param.u32 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_ai \\(.param.u32 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_all \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_af \\(.param.f64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_ad \\(.param.f64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_ap \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`.
