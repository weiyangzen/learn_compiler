# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-enum-ret.c

## Purpose
Enum return types. Passed as the underlying integer. The active entry points are `test_1`.

## Important APIs/Data Structures
Defined functions: `test_1`. Important types or tagged objects: `Echar`, `Eshort`, `Eint`, `Elonglong`. Representative backend artifacts include `.extern .func (.param.u32 %[_a-z]*) dcl_rc;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rs;`, `.extern .func (.param.u32 %[_a-z]*) dcl_ri;`, `.extern .func (.param.u64 %[_a-z]*) dcl_rll;`.

## Control Flow
`test_1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64 -fshort-enums" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through assembler-visible patterns such as `.extern .func (.param.u32 %[_a-z]*) dcl_rc;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rs;`, `.extern .func (.param.u32 %[_a-z]*) dcl_ri;` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64 -fshort-enums" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_rc;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_rs;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_ri;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u64 %\[_a-z\]*\\) dcl_rll;" 1 } }`, `{ dg-final { scan-assembler-times ".visible .func \\(.param.u32 %\[_a-z0-9\]*\\) dfn_rc(?:;|\[\r\n\]+\{)" 2 } }`, `{ dg-final { scan-assembler-times ".visible .func \\(.param.u32 %\[_a-z0-0\]*\\) dfn_rs(?:;|\[\r\n\]+\{)" 2 } }`, `{ dg-final { scan-assembler-times ".visible .func \\(.param.u32 %\[_a-z0-9\]*\\) dfn_ri(?:;|\[\r\n\]+\{)" 2 } }`, `{ dg-final { scan-assembler-times ".visible .func \\(.param.u64 %\[_a-z0-9\]*\\) dfn_rll(?:;|\[\r\n\]+\{)" 2 } }`.
