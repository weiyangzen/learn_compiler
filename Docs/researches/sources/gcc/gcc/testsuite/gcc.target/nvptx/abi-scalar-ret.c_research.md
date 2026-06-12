# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-scalar-ret.c

## Purpose
Scalar return types. In registers when <= 64 bit. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Important types or tagged objects: `ti`. Attributes explicitly exercised include `mode(TI`. Representative backend artifacts include `.extern .func dcl_rv;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rc;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rs;`, `.extern .func (.param.u32 %[_a-z]*) dcl_ri;`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for ABI parameter/return layout. Success is judged through assembler-visible patterns such as `.extern .func dcl_rv;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rc;`, `.extern .func (.param.u32 %[_a-z]*) dcl_rs;` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func dcl_rv;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_rc;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_rs;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u32 %\[_a-z\]*\\) dcl_ri;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.u64 %\[_a-z\]*\\) dcl_rll;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rti \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.f32 %\[_a-z\]*\\) dcl_rf;" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func \\(.param.f64 %\[_a-z\]*\\) dcl_rd;" 1 } }`.
