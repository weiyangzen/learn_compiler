# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/return_6_2048.c

## Purpose
This compile-only test uses GNU fixed-size vector typedefs shaped to a fixed 2048-bit SVE configuration and verifies how GCC returns them. For small widths the return fits the normal vector registers; for larger widths GCC must switch to an implicit return buffer and the caller must read the staged value back correctly.

## Important APIs/data structures
attributes/macros affecting ABI: vector_size (256, noipa; GNU vector typedefs: svint8_t, svuint8_t, svmfloat8_t, svint16_t, svuint16_t, svfloat16_t, svbfloat16_t, svint32_t, svuint32_t, svfloat32_t, svint64_t, svuint64_t, and 1 more.

## Control flow
Macro-generated `callee_*` functions return GNU fixed-size vectors whose width is large enough to require an implicit return buffer. The assembly comments show GCC staging the result through `x8` and the caller then reading the first scalar element from the stack slot it reserved for that returned object.

## Dependencies
headers: <stdint.h>; attributes: vector_size (256, noipa; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape.

## Risks
Large fixed-size vector returns are fragile because the ABI switches from register return to hidden sret storage at larger widths. A misclassification here can corrupt both the hidden return pointer path and the caller's follow-up scalar load.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -msve-vector-bits=2048 -g; `dg-final` blocks: 1; `check-function-bodies`: 1; `scan-assembler*`: 0; `dg-error`: 0.
