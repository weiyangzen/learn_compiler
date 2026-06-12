# Research: sources/gcc/gcc/config/rs6000/bmi2intrin.h

## Purpose
This header provides a PowerPC compatibility implementation of selected Intel BMI2 intrinsics so x86_64 source can be ported to `powerpc64le` with fewer source changes.

## Important APIs/Data Structures
- Inclusion is gated by `_X86GPRINTRIN_H_INCLUDED`; users are expected to include `<x86gprintrin.h>` instead of this header directly.
- Public inline functions include `_bzhi_u32`, `_mulx_u32`, and, on `__PPC64__`, `_bzhi_u64` and `_mulx_u64`.
- On `_ARCH_PWR7`, the header additionally defines `_pdep_u64`, `_pext_u64`, `_pdep_u32`, and `_pext_u32`.
- The implementations rely on scalar arithmetic and builtins such as `__builtin_popcountl`, `__builtin_clzl`, and `__builtin_bpermd`.

## Control Flow
Most functions are straight-line bit manipulations, but `_pdep_u64` and `_pext_u64` loop over the set bits of the mask operand. `_pext_u64` has a compile-time-sensitive fast path: when the mask is constant and selects at most eight bits, it constructs a constant `bpermd` control word and uses the Power bit-permute instruction; otherwise it falls back to a loop.

## Dependencies
- The umbrella x86 compatibility header `<x86gprintrin.h>`.
- `__PPC64__` for 64-bit forms and `_ARCH_PWR7` for `pdep`/`pext`.
- GCC builtins for popcount, count-leading-zeros, and bit permutation.

## Integration Points
This is a user-facing compatibility layer inside GCC's RS/6000 intrinsic set. It sits under the x86 compatibility include hierarchy and relies on the Power backend to optimize the scalar/builtin implementations appropriately.

## Risks
- The header explicitly warns that semantic and performance equivalence to x86 BMI2 is not guaranteed; source compatibility is the goal, not identical microarchitectural behavior.
- Shift-based implementations like `_bzhi_*` assume sensible input ranges; unusual counts can expose undefined-shift concerns if callers violate intrinsic expectations.
- `pdep`/`pext` performance depends heavily on whether the constant-mask fast path triggers.

## Test/Build Signals
Signals include correct umbrella-header inclusion, successful builds on 64-bit Power targets, expected availability gating for POWER7-only functions, and intrinsic tests comparing bit-manipulation results against known x86-compatible outputs.
