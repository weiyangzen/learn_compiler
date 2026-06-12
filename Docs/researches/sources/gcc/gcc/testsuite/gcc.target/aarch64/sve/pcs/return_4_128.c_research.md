# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/return_4_128.c

## Purpose
This compile-only test validates direct returns of builtin sizeless SVE vector types (`__SV*`) under a fixed 128-bit SVE configuration that collapses many operations to q-register traffic. The callers immediately reduce or extract the returned value, so the file simultaneously checks result placement and post-call usability.

## Important APIs/data structures
ACLE entry points: svaddv, svptrue_b8, svlasta; attributes/macros affecting ABI: noipa.

## Control flow
Macro-generated `callee_*` functions return a loaded scalable vector of each supported element type. Macro-generated `caller_*` functions immediately reduce numeric returns with `svaddv`/`faddv` or extract a representative lane with `svlasta` for types that are not reduced numerically. The expected function bodies pin down how results are returned and consumed at the chosen vector size.

## Dependencies
headers: <arm_sve.h>; attributes: noipa; SVE ACLE intrinsics: svaddv, svptrue_b8, svlasta; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape.

## Risks
The risk is a mismatch between type spelling and ABI lowering, especially when fixed vector size is 128 and GCC may switch between full scalable-vector operations and fixed-width register code. Numeric and non-numeric element types are both covered because they stress different return consumers.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -msve-vector-bits=128 -g; `dg-final` blocks: 1; `check-function-bodies`: 1; `scan-assembler*`: 0; `dg-error`: 0.
