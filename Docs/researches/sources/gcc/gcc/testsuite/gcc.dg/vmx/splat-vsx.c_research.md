# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/splat-vsx.c

## Purpose
This file verifies `vec_splat` on VSX-only vector element types, specifically `vector unsigned long long` and `vector double`, alongside a float control case. It ensures the VSX-enabled overloads are available and behave correctly.

## Important APIs/data structures
- `dg-options` enable `-mvsx` in addition to AltiVec.
- `dg-require-effective-target powerpc_vsx` and the Darwin skip gate execution to supported targets.
- `test()` splats one lane from `vector unsigned int`, `vector signed int`, and `vector float`.
- Expected vectors are full-lane broadcasts of the selected element.

## Control flow
- Initialize three source vectors.
- Call `vec_splat` with constant element indices `2`, `3`, and `1`.
- Use `check(vec_all_eq(...))` to compare against the broadcast expectations.

## Dependencies
- Depends on VSX-capable PowerPC target support.
- Uses `harness.h` for `check`.

## Integration points
- Covers builtin overload availability when VSX is enabled, complementing the base VMX `splat.c`.
- Helps distinguish failures in VSX header declarations from failures in classic VMX support.

## Risks
- Only a few element types are sampled; it is targeted, not exhaustive.
- Target gating means it will be skipped on unsupported platforms, so absence of coverage there is expected.

## Test/build signals
- `dg-skip-if "" { powerpc*-*-darwin* }`.
- `dg-options "-maltivec -mabi=altivec -std=gnu99 -mvsx"`.
- `dg-require-effective-target powerpc_vsx`.
- Runtime pass via `check(vec_all_eq(...))`.
