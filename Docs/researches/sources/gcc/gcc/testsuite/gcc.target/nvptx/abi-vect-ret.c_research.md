# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-vect-ret.c

## Purpose
Vector return. Return via pointer. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Important types or tagged objects: `vc1`, `vc2`, `vc4`, `vc8`, `vs1`, `vs2`, `vs4`, `vs8`. Macros/constants steering the scenario include `M`. Attributes explicitly exercised include `vector_size (1`, `vector_size (2`, `vector_size (4`, `vector_size (8`, `vector_size (16`, `vector_size (32`, `vector_size (64`. Representative backend artifacts include `.extern .func dcl_rvc1 (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rvc2 (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rvc4 (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rvc8 (.param.u64 %[_a-z0-9]*);`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for ABI parameter/return layout. Success is judged through assembler-visible patterns such as `.extern .func dcl_rvc1 (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rvc2 (.param.u64 %[_a-z0-9]*);`, `.extern .func dcl_rvc4 (.param.u64 %[_a-z0-9]*);` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Mode: { dg-do compile }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -m64" }. Final checks: `{ dg-final { scan-assembler-times ".extern .func dcl_rvc1 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rvc2 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rvc4 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rvc8 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rvs1 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rvs2 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rvs4 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`, `{ dg-final { scan-assembler-times ".extern .func dcl_rvs8 \\(.param.u64 %\[_a-z0-9\]*\\);" 1 } }`.
