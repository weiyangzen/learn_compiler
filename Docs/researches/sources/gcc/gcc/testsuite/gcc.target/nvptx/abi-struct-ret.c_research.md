# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-struct-ret.c

## Purpose
Struct return. Returned via pointer. The active entry points are `test_1`.

## Important APIs/Data Structures
Defined functions: `test_1`. Important types or tagged objects: `empty`, `a`. Macros/constants steering the scenario include `M`. Representative backend artifacts include `.extern .func dcl_rempty (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rone (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rtwo (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rfour (.param.u64 %[_a-z0-9]*);`.

## Control Flow
`test_1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for ABI parameter/return layout. Success is judged through assembler-visible patterns such as `.extern .func dcl_rempty (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rone (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rtwo (.param.u64 %[_a-z0-9]*);` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func dcl_rempty \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rone \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rtwo \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rfour \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_reight \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rbig \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".visible .func dfn_rempty \\(.param.u64 %\[_a-z0-9\]*\\)(?:;|\[\r\n\]+\{)" 2 } }`, `{ dg-final { scan-assembler-times ".visible .func dfn_rone \\(.param.u64 %\[_a-z0-9\]*\\)(?:;|\[\r\n\]+\{)" 2 } }`.
