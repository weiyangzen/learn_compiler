# Research: sources/gcc/gcc/config/i386/bmi2intrin.h

## Purpose
Exposes BMI2 general-purpose integer intrinsics, including bit-zero-high, parallel deposit/extract, and wide multiply helpers.

## Important APIs/Data Structures
- `_bzhi_u32`, `_pdep_u32`, `_pext_u32`
- 64-bit forms on x86-64: `_bzhi_u64`, `_pdep_u64`, `_pext_u64`
- `_mulx_u32` or `_mulx_u64` depending on target width
- Feature gate: `#pragma GCC target("bmi2")`

## Control Flow
When BMI2 is not already enabled, the header pushes a temporary target and defines inline wrappers. Most wrappers directly call a builtin. The `_mulx_*` helpers are implemented in C with a widened multiplication and explicit high-half store rather than a backend builtin wrapper.

## Dependencies
Requires `<x86gprintrin.h>` and backend builtins for `bzhi`, `pdep`, and `pext`. The multiply helpers rely only on standard integer widening plus the x86 width model.

## Integration Points
This header provides the user-facing scalar BMI2 API used by bitset, compression, and arithmetic code. It integrates with the frontend's GPR intrinsic umbrella rather than `<immintrin.h>`.

## Risks
The software implementation of `_mulx_*` means semantics must stay aligned with the architectural instruction even if codegen differs. Width-specific availability also matters because some APIs only exist on x86-64.

## Test/Build Signals
Compile tests should cover both 32-bit and 64-bit builds. Assembly checks for `pdep`, `pext`, and `bzhi` matter most; `_mulx_*` may need target-aware tests because the C helper can still optimize into the instruction.
