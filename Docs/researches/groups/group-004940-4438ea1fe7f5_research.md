## `sources/llvm-project/clang/lib/Headers/ppc_wrappers/xmmintrin.h`
Purpose: PowerPC-specific compatibility layer that reimplements a large subset of x86 SSE/XMM intrinsics on `powerpc64`/`powerpc64le` using VMX/VSX so x86-oriented source can compile on Power targets.

Important symbols/configuration:
- Hard error unless `NO_WARN_X86_INTRINSICS` is defined; this header is intentionally opt-in.
- Active only on `__powerpc64__` plus `__linux__`, `__FreeBSD__`, or `_AIX`; otherwise `#include_next <xmmintrin.h>`.
- Defines `_MM_SHUFFLE`, `__m128`, `__m128_u`, `__v4sf`.
- Uses feature branches such as `_ARCH_PWR7`, `_ARCH_PWR8`, `_ARCH_PWR10`, and endian conditionals.

Dependencies:
- `altivec.h`, `mmintrin.h`, hosted-only `mm_malloc.h`.
- Extensive use of VMX/VSX builtins like `vec_ld`, `vec_perm`, `vec_sqrt`, `vec_rsqrte`, `vec_cmp*`, `vec_cts`, plus inline asm for some conversions, streaming stores, and pause-like behavior.

Integration role:
- Header-only ABI shim exposing Intel SSE names while translating semantics into Power vector operations.
- Mixes pure vector forms (`_mm_add_ps`) with scalar-lane-preserving forms (`_mm_add_ss`) implemented via `vec_splat` + `vec_sel` to preserve upper lanes.

Risks:
- Semantic gaps are explicitly acknowledged: MXCSR vs FPSCR/VSCR differences, NaN/exception behavior, and ordered/unordered compare mismatches.
- `_mm_ucomi*` and `_mm_comi*` are intentionally identical here due to backend limitations; comment marks this as a FIXME.
- Many operations depend on endian-sensitive permute masks and Power ISA level; portability bugs here would be subtle.
- Approximation intrinsics (`_mm_rcp_*`, `_mm_rsqrt_*`) map to estimate instructions, not exact division/sqrt.

Study notes:
- This file is mostly pattern-based lowering from SSE idioms to AltiVec/VSX idioms.
- Good landmarks: load/store family, scalar-lane-preserving arithmetic, compare families, conversion routines, MMX interop, and `_MM_TRANSPOSE4_PS`.
- Pay attention to where the wrapper preserves x86 lane layout through byte-permute tables and where it relies on fallback scalar C semantics.

## `sources/llvm-project/clang/lib/Headers/prfchiintrin.h`
Purpose: exposes x86 `PREFETCHIT0`/`PREFETCHIT1` instruction-cache prefetch intrinsics.

Important symbols/configuration:
- Enabled only on `__x86_64__`.
- `__DEFAULT_FN_ATTRS` adds `always_inline`, `nodebug`, and `target("prefetchi")`.
- Exports `_m_prefetchit0` and `_m_prefetchit1`.

Dependencies:
- Uses `__builtin_ia32_prefetchi`.
- Local pragma blocks suppress `-Wcast-qual` when casting away `volatile`.

Integration role:
- Thin intrinsic wrappers for instruction-cache prefetch hints, intended to be pulled via `<x86intrin.h>`.

Risks:
- Effect is processor-dependent.
- Silent no-op or varying cache behavior across CPUs is expected by design.
- Header guard comment typo at end (`__PRFCHWINTRIN_H`) is cosmetic but notable.

Study notes:
- Hint values are hardcoded as `3` (`T0`) and `2` (`T1`).
- This file is representative of the “one builtin per instruction” style used across Clang intrinsic headers.

## `sources/llvm-project/clang/lib/Headers/prfchwintrin.h`
Purpose: declares x86 prefetch-for-write style interfaces.

Important symbols/configuration:
- Must be included indirectly via `<x86intrin.h>` or `_MM3DNOW_H_INCLUDED`.
- Declares `_m_prefetch(void *)` and `_m_prefetchw(volatile const void *)`.
- Wraps declarations in `extern "C"` for C++.

Dependencies:
- No builtin or implementation here; only declarations.

Integration role:
- ABI/header surface for prefetch helpers expected to be defined elsewhere in the intrinsic stack or runtime environment.

Risks:
- Since only declarations are present, behavior and calling convention depend on external definitions.
- `_m_prefetch` docs mention `PREFETCHT0`; `_m_prefetchw` docs mention `PREFETCHW`, so consumers need the right implementation source.

Study notes:
- Unlike most neighboring headers, this one is declaration-only.
- Useful to track as an interface boundary, not an implementation file.

## `sources/llvm-project/clang/lib/Headers/ptrauth.h`
Purpose: public Clang pointer-authentication API surface, mapping portable macros onto ptrauth builtins when available and to inert fallbacks otherwise.

Important symbols/configuration:
- Defines `ptrauth_key` enum and aliases for code/data/function/vtable/ObjC/init-fini signing classes.
- Defines `ptrauth_extra_data_t` and `ptrauth_generic_signature_t` as `uintptr_t`-sized types.
- Feature gate: `__has_feature(ptrauth_intrinsics) || defined(__PTRAUTH__)`.
- Key macros include `ptrauth_strip`, `ptrauth_sign_constant`, `ptrauth_sign_unauthenticated`, `ptrauth_auth_and_resign`, `ptrauth_auth_data`, `ptrauth_string_discriminator`, `ptrauth_type_discriminator`, `ptrauth_sign_generic_data`.
- Also defines ABI-facing qualifiers/macros for C++ vtables and Objective-C metadata pointers.

Dependencies:
- Relies entirely on Clang builtins like `__builtin_ptrauth_*` when enabled.
- Otherwise uses statement-expression fallback macros returning passthrough values or zero discriminators/signatures.

Integration role:
- Central compatibility layer letting source use ptrauth in portable headers while still compiling on non-ptrauth targets.
- Encodes ABI policy constants for Objective-C and init/fini pointer signing.

Risks:
- Fallback mode preserves types and buildability but removes actual security semantics.
- Null-pointer handling is explicitly tricky: authenticating signed-null/all-zero patterns can trap or differ from logical null checks.
- Many macros require compile-time constant keys/data/types; misuse may fail at compile time in real ptrauth builds.

Study notes:
- The file is both API documentation and ABI policy definition.
- Distinguish “real builtin-backed auth/sign” macros from “non-ptrauth no-op compatibility” macros.
- The ObjC/C++ qualifier macros are important because they affect emitted pointer qualifiers, not just runtime helper calls.

## `sources/llvm-project/clang/lib/Headers/ptwriteintrin.h`
Purpose: exposes Intel `PTWRITE` intrinsics for emitting values into Processor Trace packets.

Important symbols/configuration:
- Must come through `<x86intrin.h>` or `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("ptwrite")`.
- Exports `_ptwrite32`; on `__x86_64__`, also `_ptwrite64`.

Dependencies:
- Builtins `__builtin_ia32_ptwrite32` and `__builtin_ia32_ptwrite64`.

Integration role:
- Thin header-only bridge from C/C++ calls to PTWRITE instructions.

Risks:
- Target feature gated; calling from code without the feature would require proper compilation flags or function multiversioning.
- Side effects are architectural tracing side effects, not normal memory I/O.

Study notes:
- Minimal wrapper file; the main thing to remember is that width varies by target word size.

## `sources/llvm-project/clang/lib/Headers/raointintrin.h`
Purpose: exposes x86 RAO-INT atomic read-modify-write instructions as intrinsic wrappers.

Important symbols/configuration:
- Must be included via `<x86gprintrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("raoint")`.
- 32-bit intrinsics: `_aadd_i32`, `_aand_i32`, `_aor_i32`, `_axor_i32`.
- 64-bit variants under `__x86_64__`: `_aadd_i64`, `_aand_i64`, `_aor_i64`, `_axor_i64`.

Dependencies:
- Builtins `__builtin_ia32_aadd32/64`, `aand32/64`, `aor32/64`, `axor32/64`.

Integration role:
- Provides named intrinsics for specialized atomic update instructions intended for contention/weak-ordering use cases.

Risks:
- Comments explicitly warn about poor performance on hot single-threaded data.
- Semantics are “store result back” only; there is no returned prior value, unlike many standard atomics.
- Type surface is plain `int`/`long long *`, so callers must manage aliasing/alignment/concurrency expectations themselves.

Study notes:
- Good example of Clang headers documenting ISA intent and performance caveats directly in the intrinsic wrapper.
- The file is purely wrapper logic; ordering semantics live in the hardware instruction definition, not in extra C-level fences here.

## `sources/llvm-project/clang/lib/Headers/rdpruintrin.h`
Purpose: exposes AMD/X86 `RDPRU` register-read intrinsics.

Important symbols/configuration:
- Must come through `<x86intrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("rdpru")`.
- Exports generic `__rdpru(int reg_id)` and named IDs/macros `__RDPRU_MPERF`, `__RDPRU_APERF`, `__mperf()`, `__aperf()`.

Dependencies:
- Uses `__builtin_ia32_rdpru`.

Integration role:
- Small convenience layer over a single builtin, with named register selectors for common performance counters.

Risks:
- Only exposes register IDs `0` and `1` symbolically here; arbitrary `reg_id` use depends on hardware/ABI rules not documented in this file.
- No fallback path.

Study notes:
- Mixed style: function wrapper for generic access, macros for fixed register helpers.
- Useful when tracing how Clang encodes named architectural registers into intrinsics.

## `sources/llvm-project/clang/lib/Headers/rdseedintrin.h`
Purpose: exposes Intel `RDSEED` hardware random-seed instructions.

Important symbols/configuration:
- Must be included via `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("rdseed")`.
- Functions: `_rdseed16_step`, `_rdseed32_step`, and `_rdseed64_step` on `__x86_64__`.
- Return value is success flag `1/0`; random data is written through pointer.

Dependencies:
- Builtins `__builtin_ia32_rdseed16_step`, `32_step`, `64_step`.

Integration role:
- Header-only API for seed-grade hardware RNG access, distinct from register-return intrinsics.

Risks:
- Callers must handle failure/retry loops.
- Output memory is zeroed on failure per documented pseudocode, so consumers must not treat unchanged output as success.

Study notes:
- This header documents the architectural ready/not-ready protocol clearly in pseudocode.
- Width-specific split mirrors the instruction encoding family.

## `sources/llvm-project/clang/lib/Headers/riscv_bitmanip.h`
Purpose: exposes RISC-V bit-manipulation (`Zb*`) intrinsics via builtin wrappers and capability macros.

Important symbols/configuration:
- Defines capability macros: `__riscv_intrinsic_b`, `zbb`, `zbc`, `zbkb`, `zbkc`, `zbkx`.
- Includes `<stdint.h>` and uses `extern "C"` for C++.
- Availability is controlled by `__riscv_zbb`, `__riscv_zbkb`, `__riscv_zbc`, `__riscv_zbkc`, `__riscv_zbkx`, plus `__riscv_xlen`.

Dependencies:
- Uses builtins such as `__builtin_riscv_orc_b_*`, `clz/ctz`, `brev8`, `zip/unzip`, `clmul*`, `xperm*`.
- Some wrappers intentionally map to generic builtins like `__builtin_popcount`, `__builtin_bswap*`, and rotate builtins.

Integration role:
- ISA-extension-specific facade that normalizes names and separates 32-bit vs 64-bit entry points.

Risks:
- API surface is heavily gated; absent extension macros mean symbols simply do not exist.
- Some operations are exposed as macros elsewhere in LLVM headers, but this file mostly uses `static inline`; callers should watch for overload/ODR style differences.
- Using generic builtins for some ops means semantic dependence on compiler lowering rather than a dedicated RISC-V builtin.

Study notes:
- This is a clean map from extension families to functions.
- The `__riscv_xlen` split is central: several intrinsics only exist on one XLEN.
- `zbb || zbkb` sharing for `rev8/rol/ror` shows deliberate API deduplication across extension families.

## `sources/llvm-project/clang/lib/Headers/riscv_corev_alu.h`
Purpose: exposes CORE-V ALU extension intrinsics (`xcvalu`) for scalar arithmetic helpers.

Important symbols/configuration:
- Defines `__riscv_intrinsic_xcvalu`.
- Active under `__riscv_xcvalu`.
- `__DEFAULT_FN_ATTRS` is `always_inline,nodebug`.
- Functions include absolute value, signed/unsigned set-less-equal, min/max, sign/zero extension helpers, clip/clipu, and scaled add/sub variants (`addN`, `addRN`, `subN`, `subRN` and unsigned forms).

Dependencies:
- Uses both RISC-V-specific builtins and generic builtins like `__builtin_abs`, `__builtin_elementwise_min`, `__builtin_elementwise_max`.

Integration role:
- Thin convenience layer over builtins for vendor/extension-specific scalar ALU instructions.

Risks:
- Uses C `long`/`unsigned long`, so ABI width tracks target data model, not an explicit fixed-width integer type.
- Shift/count parameters use `uint8_t`; valid ranges and hardware truncation semantics are not documented here.

Study notes:
- This header mixes custom ISA builtins with generic compiler elementwise helpers.
- The `N`/`RN` suffix families appear to encode shifted or rounded scaled arithmetic; precise semantics come from the builtin/instruction definitions, not the wrapper body.

## `sources/llvm-project/clang/lib/Headers/riscv_crypto.h`
Purpose: exposes RISC-V scalar crypto (`Zk*`) intrinsics for AES, SHA-2, SM3, and SM4-related operations.

Important symbols/configuration:
- Capability macros: `__riscv_intrinsic_zkn`, `zknd`, `zkne`, `zknh`, `zks`, `zksed`, `zksh`.
- Gated by feature macros like `__riscv_zknd`, `__riscv_zkne`, etc., and by `__riscv_xlen`.
- Mixes macro-style intrinsics (`__riscv_aes32dsi`, `__riscv_aes64ks1i`, `__riscv_sm4ed`) with `static inline` wrappers.

Dependencies:
- Builtins cover AES round ops, key schedule helpers, SHA-256/SHA-512 sigma/sum functions, and SM3/SM4 helpers.

Integration role:
- Central façade for multiple crypto extension subsets, grouping related instruction families under one header.

Risks:
- API style is inconsistent: some intrinsics are function-like macros, some are inline functions.
- `__riscv_sm4ed` and `__riscv_sm4ks` macros include a trailing semicolon in the macro body; that can surprise callers in expression contexts.
- Several APIs only exist for one XLEN, especially AES32 vs AES64 and SHA-512 32-bit helper splits.

Study notes:
- Split the file mentally by extension family: AES decrypt (`zknd`), AES encrypt (`zkne`), shared key schedule, SHA (`zknh`), SM3 (`zksh`), SM4 (`zksed`).
- The AES32 instructions are immediate-style macros; the AES64 operations are inline wrappers.

## `sources/llvm-project/clang/lib/Headers/riscv_mips.h`
Purpose: exposes RISC-V `xmipsexectl` compatibility/control intrinsics with MIPS-style names.

Important symbols/configuration:
- Errors unless `__riscv` is defined.
- Defines `__riscv_intrinsic_xmipsexectl`.
- `__DEFAULT_FN_ATTRS` uses `target("xmipsexectl")`.
- Exports `__mips_pause`, `__mips_ehb`, `__mips_ihb`.

Dependencies:
- Builtins `__builtin_riscv_mips_pause`, `..._ehb`, `..._ihb`.

Integration role:
- Tiny vendor/compatibility header giving MIPS-named execution-control operations on RISC-V.

Risks:
- Semantic expectations may be confusing because the names are MIPS-flavored while the target is RISC-V.
- No extra documentation beyond names.

Study notes:
- Minimal header; the interesting part is the target feature string and naming compatibility intent.

## `sources/llvm-project/clang/lib/Headers/riscv_nds.h`
Purpose: exposes Andes-specific RISC-V intrinsics for performance bit-search/mismatch ops and bf16 conversion.

Important symbols/configuration:
- Capability macros: `__riscv_intrinsic_xandesbfhcvt`, `__riscv_intrinsic_xandesperf`.
- `__DEFAULT_FN_ATTRS` is plain `always_inline,nodebug`.
- Performance ops under `__riscv_xandesperf`, split by `__riscv_xlen`: `ffb`, `ffzmism`, `ffmism`, `flmism`.
- bf16 conversion ops under `__riscv_xandesbfhcvt`: `__riscv_nds_fcvt_s_bf16`, `__riscv_nds_fcvt_bf16_s`.

Dependencies:
- Andes-specific builtins; bf16 API depends on `__bf16` type support.

Integration role:
- Vendor extension bridge, keeping Andes intrinsics separate from standard RISC-V extension headers.

Risks:
- Meaning of the mismatch-search mnemonics is not self-evident from wrapper code alone.
- `__bf16` availability is assumed by the compiler environment; this header does not guard it further.

Study notes:
- The file is a good example of small vendor-specific intrinsic islands inside Clang headers.
- Fixed-width return types differ with XLEN (`int32_t` vs `int64_t`) for the perf helpers.

## `sources/llvm-project/clang/lib/Headers/riscv_ntlh.h`
Purpose: exposes RISC-V `Zihintntl` non-temporal locality hint intrinsics/constants.

Important symbols/configuration:
- Defines `__riscv_intrinsic_zihintntl`.
- Hard errors unless `__riscv_zihintntl` is defined.
- Defines enum constants `__RISCV_NTLH_INNERMOST_PRIVATE`, `__RISCV_NTLH_ALL_PRIVATE`, `__RISCV_NTLH_INNERMOST_SHARED`, `__RISCV_NTLH_ALL`.
- Exposes `__riscv_ntl_load` and `__riscv_ntl_store` as direct builtin macros.

Dependencies:
- Builtins `__builtin_riscv_ntl_load` and `__builtin_riscv_ntl_store`.

Integration role:
- Extremely small feature-gated header for locality-hint builtins.

Risks:
- No wrapper type checking beyond the builtin signature.
- Since the APIs are macros bound directly to builtins, debugging and symbol lookup are less transparent than with inline wrappers.

Study notes:
- The header is mostly a capability gate plus hint-level constants.
- Useful to treat as a declarative mapping, not an implementation file.

## `sources/llvm-project/clang/lib/Headers/rtmintrin.h`
Purpose: exposes Intel Restricted Transactional Memory (`RTM`) intrinsics.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- Defines transactional status constants: `_XBEGIN_STARTED`, `_XABORT_EXPLICIT`, `_XABORT_RETRY`, `_XABORT_CONFLICT`, `_XABORT_CAPACITY`, `_XABORT_DEBUG`, `_XABORT_NESTED`, `_XABORT_CODE(x)`.
- `__DEFAULT_FN_ATTRS` uses `target("rtm")`.
- Exports `_xbegin`, `_xend`, and macro `_xabort(imm)`.

Dependencies:
- Builtins `__builtin_ia32_xbegin`, `xend`, `xabort`.

Integration role:
- Canonical x86 RTM header surface for starting/ending/aborting hardware transactions.

Risks:
- `_xabort` is a macro, so argument side effects matter.
- Correct use depends on interpreting `_xbegin` status bits and abort causes; this file only supplies the constants.

Study notes:
- The constants are the main non-wrapper content here.
- `_XBEGIN_STARTED` being `~0u` is important for status testing patterns.

## `sources/llvm-project/clang/lib/Headers/s390intrin.h`
Purpose: umbrella include for SystemZ intrinsic families.

Important symbols/configuration:
- Errors unless `__s390__` is defined.
- Conditionally includes `htmintrin.h` when `__HTM__` and `vecintrin.h` when `__VEC__`.

Dependencies:
- Entirely dependent on target feature macros and the included subsystem headers.

Integration role:
- Aggregation point rather than implementation; central entry for s390-specific intrinsic subheaders.

Risks:
- Feature-conditional include behavior means available APIs vary widely by compilation flags.
- No declarations of its own.

Study notes:
- This file is purely wiring.
- In repository study, it marks how Clang organizes SystemZ intrinsics into HTM and vector subsets.

## `sources/llvm-project/clang/lib/Headers/serializeintrin.h`
Purpose: exposes x86 `SERIALIZE` instruction intrinsic.

Important symbols/configuration:
- Must be included via `<immintrin.h>`.
- Single function `_serialize(void)` with `target("serialize")`.

Dependencies:
- Uses `__builtin_ia32_serialize`.

Integration role:
- Minimal single-instruction wrapper ensuring callers can request serializing fetch/execution semantics.

Risks:
- No fallback or feature test in the API surface beyond compilation target attributes.

Study notes:
- One of the simplest intrinsic headers in the set: include guard, direct wrapper, no extra constants.

## `sources/llvm-project/clang/lib/Headers/sgxintrin.h`
Purpose: exposes Intel SGX enclave instructions through inline assembly wrappers.

Important symbols/configuration:
- Must come through `<x86intrin.h>` or `<immintrin.h>`.
- Only active when `__has_extension(gnu_asm)`.
- `__DEFAULT_FN_ATTRS` uses `target("sgx")`.
- Exports `_enclu_u32`, `_encls_u32`, `_enclv_u32`.

Dependencies:
- Uses explicit GNU inline asm with `a/b/c/d` register constraints, not compiler builtins.

Integration role:
- Low-level ABI bridge for SGX leaf invocation, returning EAX and updating a 3-element data array from EBX/ECX/EDX outputs.

Risks:
- Caller-owned `__d[]` array is both input and output register payload; misuse of size/layout would be easy.
- Inline asm ties the interface closely to x86 register ABI and GNU asm support.
- No memory clobber; behavior is limited to register and condition-code effects as declared.

Study notes:
- This file is unusual among intrinsic headers because it uses inline asm directly instead of builtins.
- Understanding the register mapping is key to using or modifying it safely.

## `sources/llvm-project/clang/lib/Headers/sha512intrin.h`
Purpose: exposes AVX/EVEX-style SHA-512 vector intrinsics for message scheduling and rounds.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS256` uses `target("sha512")` and `__min_vector_width__(256)`.
- Exports `_mm256_sha512msg1_epi64`, `_mm256_sha512msg2_epi64`, `_mm256_sha512rnds2_epi64`.

Dependencies:
- Builtins `__builtin_ia32_vsha512msg1`, `vsha512msg2`, `vsha512rnds2`.
- Uses vector types `__m256i`, `__m128i`, `__v4du`, `__v2du`.

Integration role:
- High-level intrinsic names plus extensive pseudocode documentation mapping vector lanes to SHA-512 schedule/state evolution.

Risks:
- Mixed operand widths (`__m256i` plus `__m128i`) require careful lane interpretation.
- Comments imply strict lane ordering assumptions; misuse is easy if caller state packing differs.

Study notes:
- The pseudocode is the real value here; the implementation wrappers are trivial.
- `rnds2` updates only part of the state, matching Intel’s split-state SHA intrinsic style.

## `sources/llvm-project/clang/lib/Headers/shaintrin.h`
Purpose: exposes x86 SHA-1 and SHA-256 intrinsics.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS` uses `target("sha")` and `__min_vector_width__(128)`.
- SHA-1 APIs: `_mm_sha1rnds4_epu32`, `_mm_sha1nexte_epu32`, `_mm_sha1msg1_epu32`, `_mm_sha1msg2_epu32`.
- SHA-256 APIs: `_mm_sha256rnds2_epu32`, `_mm_sha256msg1_epu32`, `_mm_sha256msg2_epu32`.

Dependencies:
- Builtins `__builtin_ia32_sha1*` and `sha256*`.
- One API (`_mm_sha1rnds4_epu32`) is macro-based to enforce immediate operand passing.

Integration role:
- Canonical header layer for Intel SHA extensions, with detailed operation comments for message schedule and round helpers.

Risks:
- Immediate operand requirement on `_mm_sha1rnds4_epu32` means non-constant `M` likely fails to compile or mis-lower.
- SHA state packing order differs from naïve `(A,B,C,D,E,...)` memory layouts; the comments must be followed carefully.

Study notes:
- This file mirrors Intel’s split functional decomposition: nexte/message helpers/rounds helpers.
- Distinguish macro vs inline function entries; only the rounds4 SHA-1 helper is macroized here.

## `sources/llvm-project/clang/lib/Headers/sifive_vector.h`
Purpose: vendor-specific SiFive RISC-V vector/tile intrinsic convenience header layered on top of `riscv_vector.h`.

Important symbols/configuration:
- Includes `"riscv_vector.h"` and enables `#pragma clang riscv intrinsic sifive_vector`.
- Defines many extension capability macros such as `__riscv_intrinsic_xsfmm32a*`, `xsfmmbase`, `xsfvcp`, `xsfvf*`, `xsfvqmacc*`.
- Most of the file is macro adapters that specialize generic builtin-like forms such as `__riscv_sf_vc_x_se`, `__riscv_sf_vc_i_se`, `__riscv_sf_vsettnt`, `__riscv_sf_vsettm`, `__riscv_sf_vsettn`, `__riscv_sf_vsettk`, `__riscv_sf_vtzero_t` for element width/LMUL variants.
- Additional variants appear under `__riscv_v_elen >= 64` and some `__riscv_xlen >= 64`.

Dependencies:
- Strongly depends on underlying declarations coming from `riscv_vector.h` plus pragma-driven intrinsic generation.
- Uses many compile-time constants for element width and LMUL encodings.

Integration role:
- Macro expansion layer that makes the underlying SiFive vector/tile primitives ergonomic and type/shape-specific.

Risks:
- This is macro-heavy, not type-safe.
- Several macros include trailing semicolons, which can be awkward in expression contexts.
- Correctness depends on hidden lower-level intrinsics not shown here; this file is largely parameterization glue.

Study notes:
- Read it as a naming/encoding table, not as executable logic.
- The pattern is “public descriptive macro name” -> “generic primitive plus encoded SEW/LMUL/tile-width constants”.

## `sources/llvm-project/clang/lib/Headers/sm3intrin.h`
Purpose: exposes x86 SM3 vector intrinsics for message schedule and rounds.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS128` uses `target("sm3")` and `__min_vector_width__(128)`.
- Exports `_mm_sm3msg1_epi32`, `_mm_sm3msg2_epi32`, and macro `_mm_sm3rnds2_epi32`.

Dependencies:
- Builtins `__builtin_ia32_vsm3msg1`, `vsm3msg2`, `vsm3rnds2`.

Integration role:
- High-level wrappers around the SM3 ISA instructions, with very detailed operation comments for packing and round evolution.

Risks:
- `_mm_sm3rnds2_epi32` is a macro and expects an immediate-like round selector semantics through `D`.
- State packing is nontrivial: comments explicitly rotate some input lanes before round processing.

Study notes:
- The pseudocode matters more than the wrapper bodies.
- `msg1` and `msg2` correspond to the two-stage SM3 schedule expansion; `rnds2` performs two rounds at a time.

## `sources/llvm-project/clang/lib/Headers/sm4evexintrin.h`
Purpose: exposes 512-bit EVEX/AVX10.2 SM4 intrinsics.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- `__DEFAULT_FN_ATTRS512` uses `target("sm4,avx10.2")` and `__min_vector_width__(512)`.
- Exports `_mm512_sm4key4_epi32` and `_mm512_sm4rnds4_epi32`.

Dependencies:
- Builtins `__builtin_ia32_vsm4key4512` and `vsm4rnds4512`.

Integration role:
- Extends the SM4 intrinsic family to 512-bit vectors with AVX10.2/EVEX-specific lowering.

Risks:
- Hard target requirement combines two features (`sm4,avx10.2`), so build configuration must match.
- No explanatory pseudocode here, unlike the 128/256-bit SM4 header.

Study notes:
- This file is intentionally minimal because the semantics mirror the narrower-width SM4 forms.

## `sources/llvm-project/clang/lib/Headers/sm4intrin.h`
Purpose: exposes x86 SM4 key-expansion and encryption round intrinsics for 128-bit and 256-bit vectors.

Important symbols/configuration:
- Must come through `<immintrin.h>`.
- Exports macro intrinsics `_mm_sm4key4_epi32`, `_mm256_sm4key4_epi32`, `_mm_sm4rnds4_epi32`, `_mm256_sm4rnds4_epi32`.
- Extensive pseudocode documents the SM4 S-box transform, linear transforms, and 4-round progression.

Dependencies:
- Builtins `__builtin_ia32_vsm4key4128/256` and `vsm4rnds4128/256`.

Integration role:
- Core x86 SM4 intrinsic API for 128-bit and 256-bit lanes; 512-bit form is split into `sm4evexintrin.h`.

Risks:
- All APIs are macros, not functions.
- State and round-key lane ordering is essential; the wrappers do nothing to protect against incorrectly packed inputs.
- Comment wording mixes “key expansion” and “encryption” families; callers need to choose the right one explicitly.

Study notes:
- The docs are the main semantic source: `key4` performs four key-schedule rounds, `rnds4` performs four cipher rounds.
- The 256-bit variants operate independently on 128-bit lanes rather than as one full 256-bit state.
