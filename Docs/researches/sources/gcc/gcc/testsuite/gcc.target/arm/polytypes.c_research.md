# Research: sources/gcc/gcc/testsuite/gcc.target/arm/polytypes.c

## Purpose
This `compile`-mode GCC ARM testsuite file is anchored by the source comment "Check that NEON polynomial vector types are suitably incompatible with" and targets `polytypes.c`.

## Important APIs/Data Structures
- Primary file-local entry points are `s64_8`, `u64_8`, `p64_8`, `s64_16`, `u64_16`, `p64_16`, `s128_8`, `u128_8`; these are the functions the testsuite drives through compilation, assembly, or execution.
- Important data shapes include `int8x8_t`, `uint8x8_t`, `poly8x8_t`, `int16x4_t`, `uint16x4_t`, `poly16x4_t`, `int8x16_t`, `uint8x16_t`, `poly8x16_t`, `int16x8_t`, which are the vector or ABI-sensitive types steering instruction selection.
- Headers `#include <arm_neon.h>` provide the intrinsic declarations, helper definitions, or feature macros the file depends on.
- Diagnostic directives `s64_8 (v64_8); /* { dg-message "use '-flax-vector-conversions'" } */`, `/* { dg-error "incompatible type for argument 1 of 's64_8'" "" { target *-*-* } .-1 } */`, `u64_8 (v64_8); /* { dg-error "incompatible type for argument 1 of 'u64_8'" } */` are substantive because the expected warning or error is the behavior being validated.

## Control Flow
- The file is mostly straight-line scaffolding across `s64_8`, `u64_8`, `p64_8`, `s64_16`, `u64_16`, `p64_16`; each function exists to expose one backend decision point with minimal noise.

## Dependencies
- Header dependencies are `#include <arm_neon.h>`.
- Target gating and build options come from directives like `/* { dg-require-effective-target arm_neon_ok } */`, `/* { dg-add-options arm_neon } */`, which define architecture, ABI, optimization, and feature availability before GCC processes the body.

## Integration Points
- The file integrates with the DejaGnu `gcc.target/arm` harness, so its downstream consumer is the GCC test runner rather than shipping runtime code.
- Diagnostic cases integrate with GCC warning/error plumbing by asserting that the front end and ARM backend surface the expected message at compile time.

## Risks
- The case is sensitive to target gating and option defaults; changes in effective-target logic or command-line composition can silently stop exercising the intended backend path.

## Test/Build Signals
- The harness mode is `dg-do compile`.
- Build and gating signals are declared in `/* { dg-require-effective-target arm_neon_ok } */`, `/* { dg-add-options arm_neon } */`.
- Expected diagnostics are declared with `s64_8 (v64_8); /* { dg-message "use '-flax-vector-conversions'" } */`, `/* { dg-error "incompatible type for argument 1 of 's64_8'" "" { target *-*-* } .-1 } */`, `u64_8 (v64_8); /* { dg-error "incompatible type for argument 1 of 'u64_8'" } */`, `s64_16 (v64_16); /* { dg-error "incompatible type for argument 1 of 's64_16'" } */`.
