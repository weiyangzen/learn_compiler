# Chunk Research: chunk_f5e9ab47688a_0002

Source path: `sources/gcc/gcc/config/arm/arm_neon.h`
Line range: 8574-16235

## Overview

This chunk covers a large middle section of GCC's ARM NEON intrinsic header. It is almost entirely generated-style `__extension__ extern __inline` wrapper code mapping public ARM NEON intrinsic names onto GCC vector operations, `__builtin_neon_*` compiler builtins, or plain C vector casts/operators.

The requested range starts at line 8574 with the closing brace of `vmla_n_s32()` from the preceding chunk, then defines 881 inline wrappers through `vreinterpret_s64_u64()`. The final line, 16235, begins the next wrapper declaration, `vreinterpret_s64_s8()`, whose signature/body are outside this chunk.

Major API families in this slice include scalar multiply-accumulate/subtract intrinsics, vector extract/reverse/select/shuffle intrinsics, structure load/store intrinsics for one to four vectors, bitwise vector operators, and the beginning of the reinterpret-cast matrix.

## APIs

- Scalar lane-style arithmetic wrappers: `vmla_n_*`, `vmlaq_n_*`, `vmlal_n_*`, `vqdmlal_n_*`, `vmls_n_*`, `vmlsq_n_*`, `vmlsl_n_*`, and `vqdmlsl_n_*` for signed, unsigned, and float vector forms. These return the corresponding vector type and call builtins such as `__builtin_neon_vmla_n*`, `__builtin_neon_vmlal*_n*`, `__builtin_neon_vmls_n*`, and saturating doubling variants.
- Extract wrappers: `vext_*` and `vextq_*` for signed, unsigned, float, and polynomial vectors. They pass two vectors and a constant lane offset to `__builtin_neon_vext*` builtins. `poly64` variants are gated with `#pragma GCC target ("fpu=crypto-neon-fp-armv8")`.
- Reverse wrappers: `vrev64*`, `vrev32*`, and `vrev16*` use `__builtin_shuffle` with constant masks to reverse elements within 64-bit, 32-bit, or 16-bit groups for supported signed, unsigned, float, and polynomial element widths.
- Bitwise select wrappers: `vbsl_*` and `vbslq_*` take an unsigned mask vector and two payload vectors, cast to the builtin operand shape, and call `__builtin_neon_vbsl*`. `poly64` forms are crypto-target scoped.
- Transpose/interleave/deinterleave wrappers: `vtrn*`, `vzip*`, and `vuzp*` return `x2` aggregate vector structs. Each creates a local `__rv`, fills `__rv.val[0]` and `__rv.val[1]` with `__builtin_shuffle`, and returns it. These contain explicit `__ARM_BIG_ENDIAN` alternate masks.
- Single-structure loads and stores: `vld1*`, `vld1q*`, `vst1*`, and `vst1q*` cover scalar pointer loads/stores, `_x2`, `_x3`, `_x4` structure forms, lane forms, and duplicate-load forms. Aggregate structure forms bridge through unions whose `__i` member is a public NEON aggregate type and whose `__o` member is an internal aggregate machine mode such as `__builtin_neon_ti`, `__builtin_neon_ei`, `__builtin_neon_oi`, or `__builtin_neon_xi`.
- Multi-structure loads and stores: `vld2*`, `vld3*`, `vld4*`, `vst2*`, `vst3*`, and `vst4*` plus selected `q`, lane, and duplicate variants call `__builtin_neon_vld[234]*` or `__builtin_neon_vst[234]*` builtins. Poly64 variants are again scoped with the crypto target pragma.
- Direct bitwise operators: `vand*`, `vorr*`, `veor*`, `vbic*`, and `vorn*` use GCC vector operators directly: `&`, `|`, `^`, `& ~`, and `| ~`. They cover signed and unsigned integer vectors in 64-bit and 128-bit shapes.
- Reinterpret wrappers: the chunk begins the `vreinterpret_*_*` cast matrix for 64-bit vector widths. It includes conversions among `poly8x8_t`, `poly16x4_t`, `float16x4_t`, `float32x2_t`, `poly64x1_t`, and `int64x1_t`/`uint64x1_t` through simple C casts. FP16 entries are conditionally compiled under `__ARM_FP16_FORMAT_IEEE || __ARM_FP16_FORMAT_ALTERNATIVE`; `poly64` entries use crypto-target pragmas.

## Control Flow

Most functions are straight-line one-return wrappers: cast operands to the builtin's expected vector or scalar mode, call the builtin, cast the result back to the public NEON type, and return. Direct bitwise wrappers skip builtins entirely and return the vector expression result.

The main nontrivial control flow is in the `vtrn`, `vzip`, and `vuzp` families. Each wrapper allocates an aggregate return object, then uses `#ifdef __ARM_BIG_ENDIAN` to choose masks appropriate to GCC vector extension indexing on big-endian targets. The false branch uses little-endian masks. Both branches assign the two aggregate fields and then return the populated struct.

Load/store aggregate wrappers use a repeated union conversion pattern. Loads declare a return union, call the builtin into the internal aggregate member, then return the public aggregate member. Lane loads use one union to convert the existing aggregate input to an internal aggregate and another for the return. Stores convert the public aggregate input through a union and pass the internal member to the builtin.

Preprocessor flow also controls API visibility. FP16 wrappers only exist when an ARM half-precision format macro is set. Poly64 and several 64-bit polynomial reinterpret/load/store/select/extract forms are wrapped in `#pragma GCC push_options`, `#pragma GCC target ("fpu=crypto-neon-fp-armv8")`, and `#pragma GCC pop_options`, making those inline bodies target-feature specific.

## State

There is no persistent runtime state in this chunk. Every wrapper is an inline function with only parameters and local temporaries.

Local state is limited to:

- `__rv` aggregate return variables in `vtrn`, `vzip`, and `vuzp`.
- Union locals named `__rv` and `__bu` used to bridge between public vector-aggregate structs and GCC internal aggregate vector modes.
- Pointer parameters for loads/stores, which are cast to builtin scalar mode pointers such as `const __builtin_neon_qi *`, `__builtin_neon_hi *`, or `__builtin_neon_sf *`.
- Immediate lane or offset parameters named `__c`; these are declared `const int` but their legal ranges are enforced by the corresponding builtin/intrinsic semantics, not by explicit checks in the wrapper bodies.

## Dependencies

- Public NEON scalar, vector, and aggregate typedefs must be defined earlier in `arm_neon.h`, including `int8x8_t`, `uint8x16_t`, `poly64x1_t`, `float16x8x4_t`, and the `x2`/`x3`/`x4` aggregate structures with `.val[]` fields.
- GCC internal vector scalar/machine-mode typedefs are required: `__builtin_neon_qi`, `__builtin_neon_hi`, `__builtin_neon_si`, `__builtin_neon_di`, `__builtin_neon_sf`, and aggregate modes including `__builtin_neon_ti`, `__builtin_neon_ei`, `__builtin_neon_oi`, and `__builtin_neon_xi`.
- Arithmetic, extract, select, and memory wrappers depend on GCC builtins named by operation and vector mode, including `__builtin_neon_vmla_n*`, `__builtin_neon_vmls_n*`, `__builtin_neon_vext*`, `__builtin_neon_vbsl*`, `__builtin_neon_vld1*`, `__builtin_neon_vld2*`, `__builtin_neon_vld3*`, `__builtin_neon_vld4*`, and matching `vst*` builtins.
- Shuffle-based wrappers depend on GCC's `__builtin_shuffle` semantics and vector-literal masks of matching unsigned element type.
- Target gating depends on preprocessor macros and pragmas: `__ARM_BIG_ENDIAN`, `__ARM_FP16_FORMAT_IEEE`, `__ARM_FP16_FORMAT_ALTERNATIVE`, and `#pragma GCC target ("fpu=crypto-neon-fp-armv8")`.
- Correct code generation depends on GCC vector extension support for direct vector bitwise operators and vector casts between same-sized NEON public types.

## Risks

- The chunk boundaries split functions: line 8574 only closes `vmla_n_s32()` from the previous chunk, and line 16235 starts `vreinterpret_s64_s8()` without including its signature continuation or body.
- The wrappers contain no runtime validation for immediate lane or offset arguments. Invalid `__c` values rely on builtin constraints and compiler diagnostics; edits that hide constants from the compiler could weaken diagnostics or produce invalid builtin calls.
- `__ARM_BIG_ENDIAN` shuffle masks are hand-encoded throughout the `vtrn`, `vzip`, and `vuzp` families. Any change must preserve both GCC vector indexing rules and ARM intrinsic lane ordering.
- Load/store wrappers cast user pointers to internal builtin scalar pointer types. This is normal for this header but sensitive to alignment, aliasing assumptions, volatile absence, and exact element-width matching.
- Aggregate load/store wrappers rely on union layout compatibility between public NEON aggregate structs and internal builtin aggregate modes. A typedef or ABI layout change outside this chunk can silently invalidate these bridges.
- FP16 APIs are conditional. Code that assumes `vld*_f16`, `vst*_f16`, or `vreinterpret_*_f16` always exist will fail on targets without either FP16 format macro.
- Poly64 APIs are scoped with crypto NEON target pragmas. Moving functions across pragma boundaries or dropping a `pop_options` would leak target options to unrelated wrappers or make poly64 wrappers unavailable/miscompiled.
- Direct bitwise wrappers use signed vector types as operands for bitwise operators. This depends on GCC vector extension behavior and should not be refactored into scalar loops or arithmetic forms without preserving bit-exact semantics.
- Reinterpret wrappers are pure casts, not conversions. Their API contract is bit reinterpretation; replacing them with numeric conversions would be a behavioral bug.

## Unresolved Cross-Chunk References

- The signature and first part of `vmla_n_s32()` precede line 8574, while this chunk contains only its closing brace.
- `vreinterpret_s64_s8()` begins at line 16235 and continues after this chunk; later `vreinterpret_s64_*` and additional reinterpret families are outside the requested range.
- Type definitions for all NEON public vector and aggregate types, internal `__builtin_neon_*` mode typedefs, and feature macros are defined earlier in the file or by GCC target headers.
- The compiler builtin implementations and their lane-range/type constraints are outside this header, in GCC's ARM NEON builtin machinery.
- This chunk shows many conditional FP16 and crypto-poly64 wrappers, but the higher-level feature selection logic that defines the controlling macros is outside the range.
