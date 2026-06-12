# Research: sources/gcc/gcc/config/loongarch/lsxintrin.h

## Purpose
This header exposes the LSX intrinsic interface for LoongArch C/C++ code. It translates user-facing vector types and intrinsic names such as `__lsx_vsll_b` or `__lsx_vrepli_w` into GCC builtins that map directly onto LSX instructions. The file is essentially a generated API surface for the 128-bit vector ISA.

## Important APIs/Data Structures
- Availability is gated by `#if defined(__loongarch_sx)`, so the interface only exists when the compiler target enables the LoongArch SX/LSX feature set.
- Core vector typedefs define strongly typed 128-bit vector lanes for signed/unsigned integers and floats: `v16i8`, `v16u8`, `v8i16`, `v8u16`, `v4i32`, `v4u32`, `v2i64`, `v2u64`, `v4f32`, and `v2f64`. Alternate `_b`, `_h`, `_w`, and `_d` forms vary alignment requirements for memory-facing use.
- User-facing alias types `__m128i`, `__m128`, and `__m128d` provide familiar SIMD carrier types with `__may_alias__`.
- The operational API is a large set of intrinsic wrappers split between:
  - `extern __inline` functions for register-register or typed operations, which cast inputs to lane-typed vectors and return builtin results cast back to `__m128i`, `__m128`, or `__m128d`.
  - `#define` wrappers for immediate-form instructions, which preserve the constant-immediate call shape expected by the builtin expander.
- Each intrinsic is documented inline with instruction operand format and machine template types, which is valuable for correlating C signatures with backend instruction patterns.

## Control Flow
There is no dynamic control flow in the conventional sense. The header participates in compile-time lowering only. User code includes the header, the preprocessor exposes the API when `__loongarch_sx` is defined, and calls/macros expand into GCC builtins like `__builtin_lsx_vsll_b` or `__builtin_lsx_vrepli_w`. The builtin expander and machine description then select the concrete LSX instruction during compilation. Inline wrappers provide type normalization by converting generic `__m128*` operands into lane-specific vector types before builtin invocation.

## Dependencies
- Depends on the compiler defining `__loongarch_sx`; without that predefine the entire intrinsic surface is absent.
- Depends on GCC builtin implementations for every named `__builtin_lsx_*` operation. This header does not supply fallback software implementations.
- Depends on GNU vector extensions and attributes such as `vector_size`, `aligned`, `__gnu_inline__`, `__always_inline__`, `__artificial__`, and `__may_alias__`.
- Implicitly depends on the LoongArch backend’s builtin tables, type checking, and instruction patterns matching the signatures encoded here.

## Integration Points
- Frontend integration: this is the public header consumed by target-specific application code, tests, and system headers that want direct LSX access.
- Builtin expansion integration: every API surface entry bridges directly into a backend builtin, making this file the user-visible contract for those builtin names.
- ABI/type integration: `__m128*` and the lane-specific typedefs must match the backend’s register width assumptions and alignment model for 128-bit vector values.
- Documentation/test integration: the repeated instruction-format comments provide a near one-to-one mapping between C intrinsic names and assembly operations, which is useful for compiler tests that validate emitted instructions.

## Risks
- The file is very large, repetitive, and likely generated; manual edits are error-prone because a single wrong cast, lane type, or immediate-width comment can silently break one intrinsic family.
- Immediate-form wrappers are macros rather than inline functions, so misuse can produce less transparent diagnostics and may duplicate side effects if arguments are not simple expressions.
- The interface is entirely gated on `__loongarch_sx`. If target feature defines diverge from actual ISA enablement, consumers may either lose the API unexpectedly or compile intrinsics for unsupported hardware.
- Because all functionality is delegated to builtins, signature drift between this header and builtin declarations in the backend would surface as compile failures or worse, type-correct but semantically wrong instruction selection.
- The `__may_alias__` carrier types intentionally relax alias analysis. That is standard for SIMD APIs, but it widens the blast radius of any misuse around strict-aliasing assumptions.

## Test/Build Signals
- Basic build signal: successful preprocessing requires `__loongarch_sx`; successful compilation additionally requires all referenced `__builtin_lsx_*` entry points to exist in the compiler.
- The header is suited to compile-only and assembly-scan tests that verify each wrapper lowers to the expected LSX mnemonic family.
- The line count and repeated wrapper structure suggest automated generation or regeneration is part of maintenance; inconsistent formatting or missing families would be a useful integrity signal during review.
- Since the file ends with wrapper families spanning integer, bit-manipulation, comparison, floating compare, and replicate operations, target tests should cover representative samples from each category rather than only a single arithmetic path.
