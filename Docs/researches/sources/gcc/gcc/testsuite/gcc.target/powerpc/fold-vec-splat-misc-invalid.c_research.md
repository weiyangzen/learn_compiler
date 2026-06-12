# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/fold-vec-splat-misc-invalid.c

## Purpose
This is a negative PowerPC testsuite case for `splat-misc-invalid`. It checks that overload resolution or constant-argument validation rejects invalid Altivec/VSX usage instead of silently folding the call.

## Important APIs/Data Structures
`vec_splat_s16`, `vec_splat_s8`, `vec_splat_u16`, `vec_splat_u8`, `vector signed short`, `vector unsigned short`, `vector signed char`, `vector unsigned char`, `testss_1`, `testss_2`

## Control Flow
Each test function makes one invalid builtin call and immediately returns the ill-typed result. Compilation is expected to stop at the marked call sites, so the control flow exists only to give the front end a concrete overload-resolution context.

## Dependencies
Headers: `#include <altivec.h>`. Target gates: `/* { dg-require-effective-target powerpc_vsx } */`. Build options: `/* { dg-options "-mvsx -O2" } */`.

## Integration Points
The main integration boundary is GCC's PowerPC vector builtin overloading in `altivec.h`, which must map the source-level call to the backend internal builtin and then to the right instruction. Expected diagnostics are also part of the contract, so the front end and builtin overload layer must keep rejecting the marked call sites with compatible messages.

## Risks
Error-message matching depends on front-end wording; harmless diagnostic text changes can break the test.

## Test/Build Signals
Mode: `/* { dg-do compile } */`. Expected diagnostics: `return vec_splat_s16 (ui);/* { dg-error "argument 1 must be a literal between -16 and 15, inclusive" } */`; `return vec_splat_u16 (si);/* { dg-error "argument 1 must be a literal between -16 and 15, inclusive" } */`; `return vec_splat_s8 (ui); /* { dg-error "argument 1 must be a literal between -16 and 15, inclusive" } */`; `return vec_splat_u8 (si);/* { dg-error "argument 1 must be a literal between -16 and 15, inclusive" } */`.
