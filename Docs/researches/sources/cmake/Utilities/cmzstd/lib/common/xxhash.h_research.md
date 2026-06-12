# Research: sources/cmake/Utilities/cmzstd/lib/common/xxhash.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_6224ff2e8a15_0001: lines 1-7077
- chunk_76e54c01210e_0002: lines 7078-7094

## Synthesized Findings

### chunk_6224ff2e8a15_0001 lines 1-7077

# Chunk Research: chunk_6224ff2e8a15_0001

Source path: `sources/cmake/Utilities/cmzstd/lib/common/xxhash.h`  
Line range: 1-7077

## Scope Summary

This chunk contains almost the entire vendored `xxhash.h` header used by CMake's bundled Zstandard copy. It includes the public API declarations, static-linking-only state layouts, and in-header implementation for xxHash 0.8.2. The file begins with local Zstandard adaptations: `XXH_NO_XXH3` is defined if not already defined, and `XXH_NAMESPACE` defaults to `ZSTD_`. As a result, public symbols are macro-renamed to `ZSTD_XXH32`, `ZSTD_XXH64`, etc., and XXH3 declarations/definitions are normally excluded in this vendored configuration unless the includer predefines/undefines around those adaptation macros.

The chunk stops at line 7077 inside the final XXH3 implementation tail, at the `#if XXH_VECTOR == XXH_AVX2` pragma-pop block. The remaining lines outside this chunk close compiler options/extern blocks/header guards and contain no major new API surface, but they are required for syntactic completion.

## APIs and Types

Public stable API:

- `XXH_versionNumber()` returns encoded version `0.8.2` via `XXH_VERSION_NUMBER`.
- `XXH_errorcode` exposes `XXH_OK` and `XXH_ERROR` for streaming functions.
- XXH32 family:
  - `XXH32(const void* input, size_t length, XXH32_hash_t seed)`.
  - Streaming when `XXH_NO_STREAM` is not defined: `XXH32_createState`, `XXH32_freeState`, `XXH32_copyState`, `XXH32_reset`, `XXH32_update`, `XXH32_digest`.
  - Canonical big-endian conversion: `XXH32_canonicalFromHash`, `XXH32_hashFromCanonical`.
  - Types: `XXH32_hash_t`, opaque `XXH32_state_t`, `XXH32_canonical_t`.
- XXH64 family, guarded by `!XXH_NO_LONG_LONG`:
  - `XXH64(const void* input, size_t length, XXH64_hash_t seed)`.
  - Streaming: `XXH64_createState`, `XXH64_freeState`, `XXH64_copyState`, `XXH64_reset`, `XXH64_update`, `XXH64_digest`.
  - Canonical big-endian conversion: `XXH64_canonicalFromHash`, `XXH64_hashFromCanonical`.
  - Types: `XXH64_hash_t`, opaque `XXH64_state_t`, `XXH64_canonical_t`.
- XXH3/XXH128 family, guarded by `!XXH_NO_XXH3` and therefore normally disabled by this Zstd adaptation:
  - One-shot 64-bit APIs: `XXH3_64bits`, `_withSeed`, `_withSecret`, `_withSecretandSeed`.
  - One-shot 128-bit APIs: `XXH3_128bits`, `_withSeed`, `_withSecret`, `_withSecretandSeed`, and compatibility `XXH128`.
  - Streaming APIs reuse `XXH3_state_t`: create/free/copy, 64-bit reset/update/digest, 128-bit reset/update/digest, including `_withSecretandSeed` reset variants.
  - 128-bit utility/canonical functions: `XXH128_isEqual`, `XXH128_cmp`, `XXH128_canonicalFromHash`, `XXH128_hashFromCanonical`.
  - Experimental/static-linking APIs: `XXH3_generateSecret`, `XXH3_generateSecret_fromSeed`.
  - Types/constants: `XXH128_hash_t`, `XXH128_canonical_t`, `XXH3_SECRET_SIZE_MIN`, `XXH3_INTERNALBUFFER_SIZE`, `XXH3_SECRET_DEFAULT_SIZE`.

Static-linking-only state layouts are exposed under `XXH_STATIC_LINKING_ONLY`, `XXH_INLINE_ALL`, or `XXH_IMPLEMENTATION`:

- `struct XXH32_state_s`: total length modulo 32 bits, large-input flag, four lanes, 16-byte tail buffer via `mem32`, `memsize`, reserved field.
- `struct XXH64_state_s`: 64-bit total length, four lanes, 32-byte tail buffer via `mem64`, `memsize`, reserved fields.
- `struct XXH3_state_s`: 64-byte-aligned accumulator, generated custom secret, 256-byte buffer, buffered size, seed/secret tracking, stripe counters, secret limit, and external secret pointer. The comments warn that this structure requires 64-byte alignment and should be allocated via `XXH3_createState()` or stack/static allocation with proper initialization.

Namespace behavior is central to this chunk. When `XXH_NAMESPACE` is set, all public function-like symbols are macro-prefixed. With the local default, callers including this header see names mapped to `ZSTD_...` symbols.

## Control Flow

Header configuration flow:

- Lines 1-20 apply local Zstandard adaptations, defaulting to disabled XXH3 and `ZSTD_` symbol namespace.
- The public header guard defines declaration-only APIs unless implementation mode is requested.
- If `XXH_INLINE_ALL` or `XXH_PRIVATE_API` is used, the header forces `XXH_STATIC_LINKING_ONLY`, changes `XXH_PUBLIC_API` to static inline/static, undefines prior public symbol macros, and renames type identifiers to avoid redeclaration when the header was already included.
- If `XXH_STATIC_LINKING_ONLY` is requested, concrete state structs and unstable/experimental declarations become visible.
- If `XXH_INLINE_ALL`, `XXH_PRIVATE_API`, or `XXH_IMPLEMENTATION` is active, the implementation section is compiled exactly once via `XXH_IMPLEM_13a8737387`.

XXH32 one-shot control flow:

- `XXH32()` optionally uses a streaming implementation when `XXH_SIZE_OPT >= 2`; otherwise it checks alignment if `XXH_FORCE_ALIGN_CHECK` is enabled.
- `XXH32_endian_align()` initializes four accumulators for inputs of at least 16 bytes, processes 16-byte stripes through `XXH32_round()`, combines rotated lanes, adds total length, and calls `XXH32_finalize()`.
- `XXH32_finalize()` processes remaining 4-byte and 1-byte tails, either with compact loops or an optional switch/jump strategy controlled by `XXH32_ENDJMP`, then avalanches with `XXH32_avalanche()`.

XXH32 streaming control flow:

- `XXH32_reset()` zeroes the state and initializes four lanes from the seed.
- `XXH32_update()` treats `NULL` input as valid only with zero length, appends to the 16-byte buffer when insufficient for a full stripe, flushes buffered bytes when full, processes full 16-byte chunks, then stores the residual tail.
- `XXH32_digest()` derives the current hash from either accumulated lanes or the seed lane for short inputs, adds total length, and finalizes over buffered tail bytes without mutating the state.

XXH64 one-shot and streaming mirror the XXH32 structure with 32-byte stripes, 8-byte lane reads, `XXH64_round()`, `XXH64_mergeRound()`, `XXH64_finalize()`, and a 64-bit total length.

XXH3 control flow, when enabled:

- Short inputs are dispatched by length:
  - 0-16 bytes use specialized constant-time functions split into 0, 1-3, 4-8, and 9-16 byte cases.
  - 17-128 and 129-240 bytes use `XXH3_mix16B()` or `XXH128_mix32B()` over selected input/secret windows.
  - Larger inputs enter long-mode accumulation.
- Long mode initializes eight accumulators, processes 64-byte stripes with a selected vector/scalar accumulation backend, scrambles accumulators after each secret block, processes a special final stripe, then merges accumulators into 64-bit or 128-bit output.
- Vector backend selection is compile-time driven by `XXH_VECTOR`, with paths for AVX512, AVX2, SSE2, NEON/WASM SIMD128, VSX/s390x, SVE, and scalar fallback.
- XXH3 streaming buffers up to 256 bytes, consumes full stripes/blocks with `XXH3_consumeStripes()`, preserves a last stripe for digest catch-up, and computes digest on a local accumulator copy so the state can continue receiving updates.
- XXH3 128-bit streaming reuses the same reset/update implementation as 64-bit streaming and only changes digest finalization.

Secret-generation flow:

- `XXH3_generateSecret()` validates output buffer/size, repeats the custom seed or default secret into the target buffer, hashes a canonical scrambler with `XXH128()`, and XOR-combines 16-byte segments.
- `XXH3_generateSecret_fromSeed()` builds the same seeded secret used by `_withSeed()` into a temporary aligned buffer and copies it out.

## State and Data

Important persistent state:

- XXH32 state tracks four accumulators, modulo-32 total length, a flag for whether at least one full 16-byte stripe was seen, and up to 15 buffered tail bytes.
- XXH64 state tracks four accumulators, 64-bit total length, and up to 31 buffered tail bytes.
- XXH3 state tracks eight accumulators, a generated custom secret for seed mode, a 256-byte streaming buffer, total length, current stripe position inside the secret block, secret-size-derived limits, seed state, and optional external secret pointer.

Important constants:

- XXH32 primes: `XXH_PRIME32_1` through `_5`.
- XXH64 primes: `XXH_PRIME64_1` through `_5`.
- XXH3 constants: 192-byte `XXH3_kSecret`, `PRIME_MX1`, `PRIME_MX2`, `XXH_STRIPE_LEN` 64, `XXH_SECRET_CONSUME_RATE` 8, `XXH_ACC_NB` 8, `XXH3_MIDSIZE_MAX` 240.

Memory access is abstracted through `XXH_read32`, `XXH_read64`, endian-specific `XXH_readLE*`/`XXH_readBE*`, and `XXH_writeLE64`. The implementation can use packed/aligned compiler extensions, direct casts, byte shifts, or `memcpy()` depending on `XXH_FORCE_MEMORY_ACCESS`. Canonical conversions always store big-endian bytes independent of host endianness.

Allocation is abstracted through `XXH_malloc`, `XXH_free`, and for XXH3 `XXH_alignedMalloc`/`XXH_alignedFree`. If `XXH_NO_STDLIB` is defined, create-state functions that rely on allocation return `NULL` through the no-op allocator.

## Dependencies

Standard/library dependencies:

- `<stddef.h>` for `size_t` and `offsetof`.
- `<stdint.h>` or `<inttypes.h>` where available for fixed-width integer types.
- `<limits.h>` for fallback integer-width detection and `ULLONG_MAX` context.
- `<string.h>` for `memcpy`, `memcmp`, and `memset`.
- `<stdlib.h>` for `malloc`/`free` unless `XXH_NO_STDLIB` or `XXH_NO_STREAM` disables that path.
- `<stdalign.h>` for C11 alignment when available.
- `<assert.h>` only when `XXH_DEBUGLEVEL >= 1`.
- Compiler intrinsic headers conditionally: `<immintrin.h>`, `<emmintrin.h>`, `<arm_neon.h>`, `<arm_sve.h>`, `<s390intrin.h>`, `<altivec.h>`, `<intrin.h>`, and `<mmintrin.h>`.

Compiler/architecture dependencies:

- GCC/Clang attributes for `const`, `pure`, `malloc`, `always_inline`, `noinline`, `unused`, `may_alias`, `packed/aligned`, and target-specific optimization pragmas.
- MSVC declspec/import/export and intrinsics for rotations, byteswaps, and wide multiplication.
- Endianness and vector selection depend on predefined compiler/target macros such as `__BYTE_ORDER__`, `__SSE2__`, `__AVX2__`, `__AVX512F__`, `__ARM_NEON__`, `__ARM_FEATURE_SVE`, `__POWER8_VECTOR__`, and `__VEC__`.

Local dependencies:

- This header is self-contained and does not include other project-local headers in this chunk.
- The local Zstandard adaptation depends on external users expecting `ZSTD_`-prefixed symbols and no XXH3 by default.

## Risks and Edge Cases

- This is a vendored upstream-style header with many macro-controlled build modes. Small macro changes can alter ABI, symbol names, visibility, allocation behavior, vector backend, and enabled API families.
- `XXH_NO_XXH3` is defined near the top for this Zstd copy. Code paths for XXH3 are visible in this chunk but normally not compiled; any attempt to enable them must account for the local adaptation and the trailing lines after 7077.
- `XXH_NAMESPACE` maps public symbols. Including this header alongside another xxHash copy requires careful macro ordering to avoid symbol or type-name collisions.
- Direct state-field access is explicitly unsupported. Static-linking state structs are exposed only for allocation; layout can change between versions.
- XXH3 state requires 64-byte alignment. Allocating it with plain `malloc()` or `new` can break SIMD-aligned paths.
- One-shot APIs assume `input` is valid for `length` bytes unless `length == 0`; many checks are assertions, not production error returns.
- `_withSecret()` APIs rely on the caller meeting `secretSize >= XXH3_SECRET_SIZE_MIN` and providing high-entropy secret data. Some internal dispatch functions assert secret size but do not return errors because public one-shot signatures have no error channel.
- `XXH3_64bits_reset_withSecret()` calls `XXH3_reset_internal()` before checking `secret == NULL` or `secretSize < XXH3_SECRET_SIZE_MIN`, while the internal function asserts the size precondition and computes derived limits. In release builds it subsequently returns `XXH_ERROR`, but debug builds can assert earlier.
- `XXH_FORCE_MEMORY_ACCESS=2` uses direct unaligned casts and can be undefined or crashing on targets without safe unaligned access.
- The vector code is sensitive to target flags and compiler behavior. Several comments document compiler-specific workarounds, optimization pragmas, and autovectorization hazards.
- `XXH32` streaming total length is modulo 32 bits, with a separate `large_len` flag to handle the threshold logic. Very long streams preserve xxHash semantics but not full byte count in the 32-bit state field.
- `XXH128_isEqual()` uses `memcmp()` on `XXH128_hash_t` and relies on the struct being compact with no padding, as noted by the implementation.

## Unresolved Cross-Chunk References

- Lines after 7077 are outside this chunk and likely close the AVX2 GCC optimization pragma, `extern "C"` block, `XXH_NO_XXH3`, `XXH_NO_LONG_LONG`, implementation guard, and final header guard. Any parser or compiler analysis must include the tail lines 7078-7094 to confirm balanced preprocessor structure.
- This chunk does not show call sites in the surrounding CMake/Zstandard sources. External usage must be researched separately to determine which APIs are actually referenced and whether consumers rely on `ZSTD_XXH32`/`ZSTD_XXH64` names only.
- If another chunk covers `xxhash.c` or Zstd wrapper code, it should verify whether this header is used declaration-only, implementation-included, or paired with a separate object file.
- Because the chunk contains an upstream vendored file, policy for local modifications likely depends on higher-level vendoring rules outside this chunk.


### chunk_76e54c01210e_0002 lines 7078-7094

# Chunk Research: chunk_76e54c01210e_0002

Source path: `sources/cmake/Utilities/cmzstd/lib/common/xxhash.h`
Line range: 7078-7094

## APIs

This chunk does not define callable APIs, types, constants, or macros. It closes the public/implementation surface established earlier in `xxhash.h`:

- Restores GCC compiler options with `#pragma GCC pop_options` when the matching optimization-control condition is active.
- Closes `extern "C"` linkage when compiled as C++.
- Closes feature/implementation preprocessor scopes for `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, and `XXH_IMPLEMENTATION`.
- Ends a Doxygen group with `@}` before the final `XXH_IMPLEMENTATION` guard close.

## Control Flow

There is no runtime control flow in this range. All behavior is compile-time preprocessor flow:

- Lines 7078-7081 complete a conditional block that emits `#pragma GCC pop_options` only for GCC, excluding Clang, when optimization is enabled and `XXH_SIZE_OPT <= 0`.
- Lines 7084-7086 close C++ `extern "C"` wrapping.
- Lines 7088-7094 close nested `#if`/`#endif` regions created earlier in the header.

## State

No runtime state is read or mutated. The visible state is compiler/preprocessor state:

- GCC option state is restored by `#pragma GCC pop_options`, requiring a matching earlier `#pragma GCC push_options`.
- C++ linkage state returns from C linkage to the surrounding default C++ linkage.
- Header inclusion/implementation state exits the active implementation block.

## Dependencies

Visible dependencies are all preprocessor/compiler dependencies:

- `__GNUC__`, `__clang__`, and `__OPTIMIZE__` compiler predefined macros.
- Project/header macros `XXH_SIZE_OPT`, `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, and `XXH_IMPLEMENTATION`.
- GCC support for `#pragma GCC pop_options`; guarded to avoid Clang and unsupported optimization modes.
- C++ compiler detection through `__cplusplus`.

## Risks

- Any mismatch with earlier `#pragma GCC push_options` would produce compiler diagnostics or leave optimization options unbalanced. This chunk assumes the opening pragma is in an earlier chunk.
- The closing `#endif` directives depend on precise nesting from earlier sections. A change to preceding feature guards can break the entire header at this tail.
- The `extern "C"` close must match an earlier open under the same `__cplusplus` condition; otherwise C++ consumers would see syntax or linkage-scope errors.
- The optimization condition includes `XXH_SIZE_OPT <= 0`; if `XXH_SIZE_OPT` is undefined before this point, the preprocessor expression would be invalid or behave unexpectedly depending on surrounding definitions.

## Unresolved Cross-Chunk References

- Matching `#pragma GCC push_options` and the full condition that opened this compiler-option scope are outside this chunk.
- The opening `extern "C"` block is outside this range.
- The opening guards for `XXH_NO_LONG_LONG`, `XXH_NO_XXH3`, and `XXH_IMPLEMENTATION` are outside this range.
- The Doxygen group opened by the closing `@}` is outside this chunk, so the documented API group name and scope must be resolved from earlier lines.

