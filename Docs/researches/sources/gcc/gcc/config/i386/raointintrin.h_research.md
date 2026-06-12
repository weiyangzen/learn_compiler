# Research: sources/gcc/gcc/config/i386/raointintrin.h

## Purpose
This header exposes RAO-INT intrinsics that perform specialized atomic add/and/or/xor updates. It is an implementation header for the x86 GPR intrinsic family and must be included through `x86gprintrin.h`.

## Important APIs/Data Structures
The main APIs are `_aadd_i32`, `_aand_i32`, `_aor_i32`, and `_axor_i32`, plus `_aadd_i64`, `_aand_i64`, `_aor_i64`, and `_axor_i64` under `__x86_64__`. The interface is pointer-based and does not define new data structures.

## Control Flow
Compile-time feature gating drives the file. It rejects direct inclusion, enables `raoint` temporarily when `__RAOINT__` is absent, defines 32-bit wrappers unconditionally within that scope, and adds 64-bit wrappers only on x86-64 targets.

## Dependencies
It depends on `_X86GPRINTRIN_H_INCLUDED`, the `__RAOINT__` and `__x86_64__` feature macros, and the builtins `__builtin_ia32_aadd32`, `__builtin_ia32_aand32`, `__builtin_ia32_aor32`, `__builtin_ia32_axor32`, and their 64-bit counterparts.

## Integration Points
This file extends GCC's low-level atomic-instruction intrinsic layer. It integrates with backend builtin expansion for RAO-INT instructions and with user-visible x86 intrinsic headers through `x86gprintrin.h`.

## Risks
The APIs mutate memory through raw pointers, so signature stability matters for ABI and diagnostics. The main maintenance risk is inconsistent feature gating between the 32-bit and 64-bit entry points, which would expose the wrong surface on one multilib.

## Test/Build Signals
Useful coverage includes compile tests for direct-inclusion rejection, visibility of 32-bit APIs on all x86 targets, 64-bit API visibility only on x86-64, and codegen tests that confirm the correct builtins are selected.
