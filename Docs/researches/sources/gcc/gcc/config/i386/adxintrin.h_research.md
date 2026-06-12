# Research: sources/gcc/gcc/config/i386/adxintrin.h

## Purpose
This header exposes GCC intrinsics for Intel ADX carry/borrow operations. It provides inline wrappers for add-with-carry and subtract-with-borrow builtins used in multiprecision arithmetic.

## Important APIs/data structures
The public APIs are `_subborrow_u32`, `_addcarry_u32`, `_addcarryx_u32`, and the x86_64-only `_subborrow_u64`, `_addcarry_u64`, `_addcarryx_u64`. Each wrapper forwards directly to a GCC builtin such as `__builtin_ia32_addcarryx_u32`.

## Control flow
There is no complex control flow; each intrinsic is a single always-inline call-through. A preprocessor guard rejects direct inclusion and requires `<x86gprintrin.h>`, while `__x86_64__` gates the 64-bit variants.

## Dependencies
This header depends on GCC’s x86 builtin set and on the umbrella header `_X86GPRINTRIN_H_INCLUDED`. It assumes the target compiler understands the ADX builtins.

## Integration points
Integration is at the user-source level: C/C++ code includes the umbrella intrinsic header, then the compiler lowers these wrappers directly to target-specific RTL/assembly through the x86 builtin machinery.

## Risks
The main risk is misuse of include ordering or target support assumptions. Because these wrappers are ABI-visible through pointer outputs and carry flags, any builtin signature mismatch would break multiprecision code generation in subtle ways.

## Test/build signals
Build signals include successful parsing only when included through the proper umbrella header. Useful tests compile the wrappers on 32-bit and 64-bit x86 and verify that generated code uses ADX-capable instructions or the expected builtin lowering path.
