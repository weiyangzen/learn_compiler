## `sources/llvm-project/clang/lib/Headers/hexagon_types.h`
Purpose: target support header for Hexagon/QDSP6 scalar-vector/HVX programming. It defines 32-bit and 64-bit “vector” scalar containers, C/C++ accessors/builders, backward-compatible `Q6*` aliases, HVX packed vector types, and UDMA descriptor layouts.

Important symbols/configuration:
- Includes `hexagon_protos.h`; many higher-level helpers depend on target intrinsics declared there.
- Protects POSIX `B0` with `#pragma push_macro/pop_macro`.
- New API family: `HEXAGON_Vect64`, `HEXAGON_Vect32`, `HEXAGON_Vect64C`, `HEXAGON_Vect32C`, `HVX_Vect`, `HVX_Vector*`.
- Legacy compatibility family: `Q6Vect64`, `Q6Vect32`, `Q6Vect64C`, `Q6Vect32C`, `Q6VecPred*`.
- Target switches:
  - `__hexagon__`: use union-based update macros for `HEXAGON_*`.
  - `__qdsp6__`: same idea for legacy `Q6*`.
  - `__HVX__`, `__HVX_ARCH__`, `__HVX_LENGTH__`: enable HVX types and choose 64-byte vs 128-byte vector widths.
- UDMA constants and packed bitfield-ish descriptor structs:
  - `hexagon_udma_descriptor_type0_t`
  - `hexagon_udma_descriptor_type1_t`

Dependencies/integration role:
- Serves as the Clang-installed ABI-facing header for Hexagon codegen consumers.
- Bridges C macros, C++ wrappers, and target builtins so frontend code can express lane extraction/insertion without spelling builtins directly.
- HVX C++ wrapper default constructor depends on `Q6_W_vcombine_VV` and `Q6_V_vzero()` from the prototype header.

Risks:
- Union reinterpretation and fallback shift/mask paths encode byte/halfword ordering assumptions; portability is target/ABI dependent.
- Some fallback setters do not mask the highest inserted lane (`PUT_H3`, `PUT_B7`, `Q6` equivalents), so signed inputs rely on intended sign-extension semantics.
- Duplicated `HEXAGON_*` and `Q6*` APIs are near-clones, which raises drift risk.
- UDMA structs use C bitfields plus pointers; layout is compiler/ABI sensitive and should be treated as binary interface definitions, not portable wire formats.

Study notes:
- Read this as three layers: scalar-vector packing macros, C++ convenience wrappers, then HVX/UDMA target-specific ABI types.
- The “vector” 32/64-bit types are not SIMD vectors; they are integer containers with lane-oriented access macros.
- `HVX_VectorPair` splitting/combining is implemented with unions over true vector types, unlike the scalar pack/unpack helpers.

## `sources/llvm-project/clang/lib/Headers/hlsl.h`
Purpose: umbrella public HLSL header for Clang. It assembles basic types, traits, intrinsic declarations/definitions, compatibility overloads, and optional SPIR-V helpers.

Important symbols/configuration:
- Clang-only warning suppression around the header body:
  - ignores `-Whlsl-dxc-compatability`
- Includes:
  - `hlsl/hlsl_basic_types.h`
  - `hlsl/hlsl_detail.h`
  - `hlsl/hlsl_alias_intrinsics.h`
  - `hlsl/hlsl_compat_overloads.h` only when `__HLSL_VERSION <= __HLSL_202x`
  - `hlsl/hlsl_intrinsics.h`
  - `hlsl/hlsl_spirv.h` only under `__spirv__`

Dependencies/integration role:
- This is the entrypoint user code is expected to include.
- Include order matters: type aliases and traits come before alias/inline intrinsic definitions.

Risks:
- Compatibility overloads are version-gated; behavior and overload set differ by HLSL language mode.
- Diagnostic suppression hides DXC-compat warnings inside these headers by design, so frontend regressions may be less visible during header compilation.

Study notes:
- Use this file as the dependency map for the HLSL header subsystem.
- The split between `alias_intrinsics` and `intrinsics` is important: some operations map directly to builtins, others are header-only implementations.

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_alias_intrinsics.h`
Purpose: declares HLSL intrinsic overloads that are best lowered as frontend builtins rather than expressed as header-only code.

Important symbols/configuration:
- Attribute macros:
  - `_HLSL_BUILTIN_ALIAS(builtin)` -> `clang_builtin_alias`
  - `_HLSL_AVAILABILITY(...)`
  - `_HLSL_AVAILABILITY_STAGE(...)`
  - 16-bit gated variants `_HLSL_16BIT_AVAILABILITY*`
- Generated declarations are pulled from `hlsl_alias_intrinsics_gen.inc`.
- Handwritten builtin aliases:
  - `mul` for vector-matrix, matrix-vector, matrix-matrix
  - `transpose`
  - `select` for scalar and vector conditions

Dependencies/integration role:
- Depends on `vector`, `matrix`, and `__detail::enable_if_t` / `is_arithmetic` from earlier headers.
- Complements `hlsl_intrinsics.h`: elementwise/scalar cases stay inline there, matrix-lowering cases land here so Clang can lower to matrix intrinsics.

Risks:
- Availability behavior changes when `__HLSL_ENABLE_16_BIT` is absent: 16-bit overload declarations may disappear or degrade to empty attribute expansions.
- The overload set is intentionally selective; callers may see surprising resolution differences versus DXC if types do not exactly match supported forms.

Study notes:
- The key design is “declare, don’t implement” for operations that need target-aware lowering.
- `select` is broader than plain ternary syntax because it covers vector-bool conditions and scalar splats.

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_basic_types.h`
Purpose: defines the foundational scalar, vector, and matrix typedef surface for HLSL programs.

Important symbols/configuration:
- Scalar aliases:
  - 16-bit gated: `uint16_t`, `int16_t`, `float16_t`
  - always: `int32_t`, `uint`, `uint32_t`, `float32_t`, `uint64_t`, `int64_t`, `float64_t`
- Exhaustive vector typedef families (`bool1`..`bool4`, `float4`, `int64_t3`, etc.).
- Exhaustive matrix typedef families (`float4x4`, `uint3x2`, `double2x3`, etc.).
- 16-bit vector/matrix families are gated by `__HLSL_ENABLE_16_BIT`.

Dependencies/integration role:
- Relies on Clang HLSL builtin `vector<T, N>` and `matrix<T, R, C>` types already being understood by the frontend.
- Provides the canonical names used by all later intrinsic headers.

Risks:
- Type-width assumptions are embedded directly in typedefs; e.g. `uint64_t` is `unsigned long`, so correctness depends on the HLSL/Clang data model matching intended widths.
- This file is mostly mechanical duplication; omissions or mismatched aliases are easy to introduce and hard to spot.
- `half*` aliases are always declared, while some 16-bit support is separately gated, so frontend support must already define `half`.

Study notes:
- This file is the vocabulary layer, not behavior.
- The naming pattern is systematic: scalar name + vector length or `RxC` matrix shape.

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_compat_overloads.h`
Purpose: adds deprecated compatibility overloads that emulate DXC-era permissive conversions for older HLSL modes.

Important symbols/configuration:
- Deprecation macros:
  - `_DXC_DEPRECATED_64BIT_FN`
  - `_DXC_DEPRECATED_INT_FN`
  - `_DXC_DEPRECATED_VEC_SCALAR_FN`
- Macro generators for unary/binary/ternary overload families across double, integer, and matrix inputs.
- Handwritten compatibility shims for:
  - `clamp`, `lerp`, `max`, `min` vector/scalar mixing
  - many math intrinsics (`acos`, `atan2`, `pow`, `sqrt`, etc.)

Dependencies/integration role:
- Depends on base typedefs (`float2`, `int64_t4`, `matrix<...>`) and `__detail::enable_if_t`.
- Included only for `__HLSL_VERSION <= __HLSL_202x`, so it is explicitly a legacy/transition layer.

Risks:
- Many overloads silently cast 64-bit or integer inputs to `float`, losing precision by design.
- The header intentionally preserves legacy lowering rather than type safety.
- `isinf` deprecation annotations use `_DXC_DEPRECATED_64BIT_FN(fn)` with `fn` literally undefined in that scope; that looks like a local typo and would produce a bad diagnostic string if accepted.
- Compatibility overload proliferation increases overload-resolution complexity and can mask intended modern API usage.

Study notes:
- Treat these as migration shims, not preferred APIs.
- The recurring pattern is “accept old type, cast to float/vector<float>/matrix<float>, forward to real intrinsic.”

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_detail.h`
Purpose: small internal metaprogramming/utility layer used by the HLSL headers.

Important symbols/configuration:
- `__detail::is_same`
- `__detail::enable_if`, `enable_if_t`
- `__detail::bit_cast` overloads for scalars, vectors, matrices using `__builtin_bit_cast`
- `__detail::is_arithmetic` wrapping `__is_arithmetic`

Dependencies/integration role:
- Supplies the SFINAE and bit reinterpretation primitives used by intrinsic declarations and inline implementations.
- Keeps the public namespace surface smaller by isolating helper traits under `hlsl::__detail`.

Risks:
- `bit_cast` only checks `sizeof(U) == sizeof(T)`; it does not encode alignment or trivially-copyable constraints at the template level, relying on the builtin to reject bad cases.
- Header guard name uses `DETAILS` while filename is `detail`; harmless, but easy to misread during maintenance.

Study notes:
- This is intentionally minimal, closer to a tiny `<type_traits>` substitute than a full utility library.
- `is_same` uses lowercase `value`, while `is_arithmetic` uses uppercase `Value`; that inconsistency matters when scanning call sites.

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_intrinsic_helpers.h`
Purpose: shared inline helper implementations for HLSL intrinsics that need fallback logic or target-specific branching.

Important symbols/configuration:
- Numeric helpers:
  - `length_impl`
  - `dot2add_impl`
  - `mul_vec_impl`
  - `reflect_impl`
  - `refract_impl`
  - `fmod_impl`, `fmod_vec_impl`
  - `smoothstep_impl`
  - `lit_impl`
  - `faceforward_impl`
  - `firstbithigh_impl`
  - `ddx_impl`, `ddy_impl`, `fwidth_impl`
- Uses `__has_builtin(...)` to prefer SPIR-V or DX builtins when available.
- `__DIRECTX__` switches change `fmod` semantics and `firstbithigh` post-processing.

Dependencies/integration role:
- Included by `hlsl_intrinsics.h`; these are the implementation substrate for many inline intrinsics and generated declarations.
- Bridges frontend builtins with portable header fallbacks.

Risks:
- Several helpers assume other intrinsics already exist (`dot`, `sqrt`, `mad`, `select`, `frac`, `abs`, `or`, `saturate`), so include order and generated declarations are critical.
- `firstbithigh_impl` compensates for a documented DirectX bit-order mismatch; that is a subtle correctness hotspot.
- `refract_impl` computes `sqrt(K)` before masking negative `K` with `select`, so behavior depends on backend treatment of invalid sqrt inputs.
- Double-vector `mul_vec_impl` manually unrolls with `[unroll]`, making correctness/performance partially backend-dependent.

Study notes:
- This file is where semantic differences between SPIR-V and DirectX are normalized.
- Helpers are mostly “policy” code: pick builtin if available, otherwise spell the math in HLSL.

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_intrinsics.h`
Purpose: primary inline implementation/declaration header for HLSL intrinsics.

Important symbols/configuration:
- Includes `hlsl_intrinsic_helpers.h`.
- Pulls generated inline/detail declarations from `hlsl_inline_intrinsics_gen.inc`.
- Handwritten intrinsics in the visible portion:
  - bit reinterpretation: `asfloat`, `asint`, `asuint`
  - 16-bit gated: `asint16`, `asuint16`
  - split-double `asuint(double, out uint, out uint)` builtin aliases
  - `firstbithigh`
  - `mul` cases 1,2,3,4,5,7

Dependencies/integration role:
- Works with `hlsl_alias_intrinsics.h` to cover the full overload matrix for `mul`.
- Depends heavily on `__detail` traits/helpers and on builtin alias macros defined earlier.

Risks:
- Overload partitioning is spread across generated content, this header, and `hlsl_alias_intrinsics.h`; missing one side can produce incomplete intrinsic coverage.
- `firstbithigh` returns `uint`/`vector<uint, N>` even for signed inputs, matching the helper contract but worth noting for callers.
- 16-bit variants are shader-model gated and disappear outside `__HLSL_ENABLE_16_BIT`, so code using them is configuration-sensitive.

Study notes:
- The visible pattern is: reinterpretation intrinsics use `bit_cast`, arithmetic/simple structural intrinsics are inline, backend-sensitive matrix forms are aliased elsewhere.
- The split-double `asuint` overloads are pure declarations tied directly to a builtin, not header implementations.

## `sources/llvm-project/clang/lib/Headers/hlsl/hlsl_spirv.h`
Purpose: minimal SPIR-V-specific type helpers exposed under `hlsl::vk`.

Important symbols/configuration:
- `integral_constant<T, v>`
- marker `Literal<T>`
- type aliases:
  - `SpirvType<Opcode, Size, Alignment, Operands...>`
  - `SpirvOpaqueType<Opcode, Operands...>`
- Both aliases wrap frontend builtin `__hlsl_spirv_type<...>`.

Dependencies/integration role:
- Included only when `__spirv__` is defined from the umbrella header.
- Provides a typed surface for SPIR-V entities without exposing the raw builtin spellings directly.

Risks:
- This file is thin by design; any semantic guarantees come from the compiler builtin, not from header logic.
- Template parameters like `Opcode`, `Size`, and `Alignment` are ABI/codegen-relevant and unchecked here.

Study notes:
- The namespace split `hlsl::vk` signals that this is target-specific augmentation, not generic HLSL syntax support.
- `SpirvOpaqueType` is just the zero-size/zero-alignment specialization pattern.

## `sources/llvm-project/clang/lib/Headers/hresetintrin.h`
Purpose: x86 intrinsic wrapper for the `HRESET` instruction.

Important symbols/configuration:
- Hard include discipline:
  - errors unless included via `<x86gprintrin.h>` (`__X86GPRINTRIN_H`)
- Defined only when `__has_extension(gnu_asm)` is true.
- Default attributes: always inline, nodebug, target feature `"hreset"`.
- Exposes one intrinsic: `_hreset(int __eax)`

Dependencies/integration role:
- Thin frontend header that maps a C call to inline GNU asm: `hreset $0` with operand in `eax`.
- Part of Clang’s x86 intrinsic-header stack rather than a standalone API.

Risks:
- GNU asm requirement means availability differs by frontend mode.
- Uses inline asm instead of a builtin, so parsing/constraint behavior is toolchain-sensitive.
- The mask semantics are entirely delegated to the CPU instruction; the header performs no validation.

Study notes:
- This is a canonical “one instruction, one wrapper” header.
- The target attribute allows using the intrinsic in TU code even when the whole file is not globally compiled for `hreset`.

## `sources/llvm-project/clang/lib/Headers/htmintrin.h`
Purpose: architecture-specific hardware transactional memory support header for PowerPC and s390.

Important symbols/configuration:
- Requires `__HTM__`.
- On PowerPC:
  - typedefs for transaction status/failure registers: `texasr_t`, `texasru_t`, `texasrl_t`, `tfiar_t`, `tfhar_t`
  - state constants and many bit-extraction macros for TEXASR/TEXASRU fields
- On s390:
  - `tbegin` condition-code constants
  - `_HTM_FIRST_USER_ABORT_CODE`
  - packed/aligned transaction diagnostic block `struct __htm_tdb`
  - retry helpers:
    - `__builtin_tbegin_retry`
    - `__builtin_tbegin_retry_nofloat`

Dependencies/integration role:
- Provides the low-level register/status vocabulary consumed by higher-level XL-compat wrappers in `htmxlintrin.h`.
- Wraps compiler builtins such as `__builtin_tbegin`, `__builtin_tx_assist`, `__builtin_tbegin_nofloat`.

Risks:
- PowerPC bitfield extraction macros use `1 << SIZE`; large `SIZE` values would overflow `int`, though current call sites appear small.
- Macro-heavy register decoding is easy to misuse because input bit numbering is encoded indirectly.
- s390 diagnostic block layout is explicitly binary/packed and therefore ABI-sensitive.
- PowerPC macro names `_TEXASR_IMPLEMENTAION_SPECIFIC` / `_TEXASRU_IMPLEMENTAION_SPECIFIC` contain a spelling typo in the identifier.

Study notes:
- This file is mostly raw status decoding and retry scaffolding, not polished end-user ergonomics.
- The two architecture branches are conceptually separate APIs sharing only the “HTM” umbrella name.

## `sources/llvm-project/clang/lib/Headers/htmxlintrin.h`
Purpose: XL-compiler-compatible HTM wrapper layer built on top of Clang/GCC-style builtins.

Important symbols/configuration:
- Requires `__HTM__`; includes `htmintrin.h`.
- PowerPC branch:
  - buffer access macros: `_TEXASR_PTR`, `_TEXASRU_PTR`, `_TEXASRL_PTR`, `_TFIAR_PTR`
  - `TM_buff_type[16]`
  - wrappers: `__TM_simple_begin`, `__TM_begin`, `__TM_end`, `__TM_abort`, `__TM_named_abort`, `__TM_resume`, `__TM_suspend`
  - failure-query helpers: `__TM_is_user_abort`, `__TM_is_illegal`, `__TM_is_conflict`, `__TM_failure_code`, etc.
- s390 branch:
  - similar XL-compat wrappers using `__builtin_tbegin_nofloat`, `__builtin_tend`, `__builtin_tabort`
  - extra `__TM_non_transactional_store`

Dependencies/integration role:
- Depends directly on the low-level constants/macros/types from `htmintrin.h`.
- Gives users a stable XL-flavored API while Clang lowers to native builtins.

Risks:
- PowerPC buffer helpers assume a fixed 16-byte memory layout and cast raw bytes to register-width pointers; that is ABI and alignment sensitive.
- `__TM_begin` manually populates failure buffers differently on 32-bit vs 64-bit PowerPC, so mixed-ABI maintenance is delicate.
- s390 diagnostics trust `struct __htm_tdb::format == 1`; malformed or stale buffers silently degrade results.
- Many wrappers use `__builtin_expect(..., 1)`, encoding optimistic execution bias that is performance-oriented but not semantically meaningful.

Study notes:
- This header is the ergonomic layer; `htmintrin.h` is the status/bits layer.
- On PowerPC, `__TM_nesting_depth` has dual behavior: live status when currently transactional, saved-buffer status otherwise.
