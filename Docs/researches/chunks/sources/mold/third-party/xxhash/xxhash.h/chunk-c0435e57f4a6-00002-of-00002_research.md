## `sources/mold/third-party/xxhash/xxhash.h`

Partial view of the tail of xxHash’s header implementation, focused on XXH3 128-bit streaming helpers, 128-bit hash utilities, canonical byte representation, and secret generation.

Purpose:
This chunk completes parts of the XXH3/XXH128 API implementation. It exposes public functions for resetting, updating, and digesting 128-bit streaming hashes, comparing 128-bit hashes, converting hashes to/from canonical big-endian form, and generating XXH3 secrets from arbitrary seeds.

Important symbols/configuration:
- `XXH3_128bits_reset_withSeed`, `XXH3_128bits_reset_withSecretandSeed`, `XXH3_128bits_update`
  - Thin wrappers over the corresponding 64-bit XXH3 streaming state functions.
  - Reuse the same `XXH3_state_t` machinery.
- `XXH3_128bits_digest`
  - Selects `state->extSecret` or `state->customSecret`.
  - For long inputs, calls `XXH3_digest_long` then `XXH3_finalizeLong_128b`.
  - For short/midsize inputs, dispatches to `XXH3_128bits_withSeed` if `state->useSeed`, otherwise `XXH3_128bits_withSecret`.
- `XXH128_isEqual`
  - Uses `memcmp` over `XXH128_hash_t`; relies on comment assertion that the struct has no padding.
- `XXH128_cmp`
  - `qsort`-compatible comparator.
  - Compares `high64` first, then `low64`.
- `XXH128_canonicalFromHash`
  - Produces canonical byte layout by storing high 64 bits then low 64 bits in big-endian order.
  - Uses `XXH_CPU_LITTLE_ENDIAN`, `XXH_swap64`, and `XXH_memcpy`.
- `XXH128_hashFromCanonical`
  - Reads canonical representation via `XXH_readBE64`.
- `XXH3_generateSecret`
  - Validates output buffer and minimum size.
  - Repeats `customSeed` into `secretBuffer`, or uses `XXH3_kSecret` when custom seed size is zero.
  - Scrambles 16-byte segments with repeated `XXH128` hashes.
- `XXH3_generateSecret_fromSeed`
  - Builds a default-size secret using `XXH3_initCustomSecret`.
- Configuration guards:
  - Code is inside `XXH_IMPLEMENTATION`, `!XXH_NO_XXH3`, and `!XXH_NO_LONG_LONG`.
  - Streaming APIs are additionally guarded by `!XXH_NO_STREAM`.
  - GCC AVX2 optimization pragmas are popped near the end under specific compiler/optimization conditions.

Dependencies:
- Standard C: `<string.h>` for `memcmp`, `memcpy`.
- Internal xxHash helpers/macros visible by reference:
  - `XXH_PUBLIC_API`, `XXH_NOESCAPE`, `XXH_FORCE_INLINE`, `XXH_ALIGN`
  - `XXH_ASSERT`, `XXH_STATIC_ASSERT`
  - `XXH_ACC_ALIGN`, `XXH_SEC_ALIGN`
  - `XXH3_MIDSIZE_MAX`, `XXH_ACC_NB`, `XXH_STRIPE_LEN`
  - `XXH_SECRET_MERGEACCS_START`, `XXH3_SECRET_SIZE_MIN`, `XXH_SECRET_DEFAULT_SIZE`
  - endian helpers such as `XXH_readLE64`, `XXH_writeLE64`, `XXH_readBE64`, `XXH_swap64`.

Integration role:
This is vendored hash implementation code used as a header-only or implementation-in-header dependency. For mold or other binary tooling, these APIs provide fast deterministic hashing and canonical serialization of 128-bit hash values, which matters for stable cross-platform behavior.

Risks:
- `XXH128_isEqual` depends on `XXH128_hash_t` having no padding; ABI/layout changes would break equality semantics.
- `XXH128_cmp` directly casts `void*` to `XXH128_hash_t*`; callers must pass properly aligned objects.
- `XXH3_generateSecret` has different behavior under debug vs production: debug asserts, production returns `XXH_ERROR`.
- Secret generation mutates caller-provided buffers and requires `secretSize >= XXH3_SECRET_SIZE_MIN`.
- Canonical conversion assumes the internal endian helpers are correct and that canonical format remains high64-first.

Study notes:
- The 128-bit streaming API deliberately reuses 64-bit reset/update state handling; only digest finalization differs.
- Canonical representation is big-endian and portable, unlike raw struct memory.
- Secret generation is deterministic: repeated seed material is mixed with XXH128-derived 16-byte scramblers.
- The final `#pragma GCC pop_options` indicates earlier code temporarily changed GCC optimization options for AVX2 builds.
