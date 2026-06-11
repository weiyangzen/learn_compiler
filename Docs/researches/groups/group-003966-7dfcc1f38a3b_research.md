## `sources/bpf-next/lib/crypto/tests/sha256-testvecs.h`
- Purpose: generated SHA-256 test vector table for KUnit/template-based hash and HMAC validation.
- Important symbols: `hash_testvecs[]` maps `data_len` to 32-byte `digest`; lengths intentionally hit edge cases around SHA-256 block boundaries (`63/64/65`, `127/128/129`, multi-page-ish sizes like `4096`, `16384`). `hash_testvec_consolidated` and `hmac_testvec_consolidated` are compact aggregate oracles for broader template tests.
- Dependencies/integration: depends on `u8`, `size_t`, and `SHA256_DIGEST_SIZE`; included by `sha256_kunit.c`, which feeds these symbols into `hash-test-template.h`.
- Risks/study notes: symbols are generic (`hash_testvecs`, `hash_testvec_consolidated`), so the header is meant for single-TU inclusion only. Because it is generated, correctness hinges on the generator script and regeneration discipline if vector policy changes.

## `sources/bpf-next/lib/crypto/tests/sha256_kunit.c`
- Purpose: wires SHA-256 and HMAC-SHA256 into the shared KUnit hash test template, then adds SHA-256-specific tests and a benchmark for `sha256_finup_2x()`.
- Important symbols/config: macro block defines `HASH_*` and `HMAC_*` names before including `hash-test-template.h`; extra tests are `test_sha256_finup_2x`, `test_sha256_finup_2x_defaultctx`, `test_sha256_finup_2x_hugelen`, and `benchmark_sha256_finup_2x`.
- Dependencies: `<crypto/sha2.h>`, local `sha256-testvecs.h`, KUnit helpers, VM allocation helpers, and template-provided utilities such as `test_buf`, `rand_bytes`, `rand_length`, `hash_suite_init`, `benchmark_hash`.
- Integration role: validates normal digest/HMAC behavior via the template, then specifically checks the optimized dual-finup API against scalar `update/final`, including guarded-buffer OOB detection and large `bytecount` handling.
- Risks/study notes: `alloc_guarded_buf()` only uses `vmalloc()` plus end-of-allocation placement; the comment says “followed by an unmapped page”, but this implementation does not explicitly reserve a guard page in the visible code. `test_sha256_finup_2x()` also asserts the input ctx is not modified, so callers must expect `sha256_finup_2x()` to be logically const over the supplied initial state.

## `sources/bpf-next/lib/crypto/tests/sha3-testvecs.h`
- Purpose: generated vector header for SHA3-256 plus consolidated SHAKE128/SHAKE256 output checks.
- Important symbols: `hash_testvecs[]` for SHA3-256 only; `hash_testvec_consolidated`; `shake128_testvec_consolidated`; `shake256_testvec_consolidated`.
- Dependencies/integration: depends on `SHA3_256_DIGEST_SIZE`; consumed by `sha3_kunit.c` and likely by `hash-test-template.h` for the SHA3-256 subset.
- Integration role: supports exhaustive variable-length SHA3-256 tests and aggregate verification of many SHAKE outputs without storing every individual output.
- Risks/study notes: this header covers SHA3-256 vectors, not SHA3-224/384/512 one-shot cases; those are hardcoded separately in `sha3_kunit.c`. Boundary lengths again emphasize sponge rate transitions (`135/136` are not present here, but `63/64/65`, `127/128/129` still exercise common alignment edges).

## `sources/bpf-next/lib/crypto/tests/sha384-testvecs.h`
- Purpose: generated SHA-384 digest and consolidated HMAC test vectors.
- Important symbols: `hash_testvecs[]`, `hash_testvec_consolidated`, `hmac_testvec_consolidated`; digests are 48 bytes via `SHA384_DIGEST_SIZE`.
- Dependencies/integration: included by `sha384_kunit.c`; used through `hash-test-template.h` after macro binding.
- Integration role: provides deterministic test coverage across tiny inputs, block-boundary-adjacent inputs, and larger sizes.
- Risks/study notes: same single-TU naming constraint as the other generated headers. Study the chosen lengths as a pattern reused across the SHA-2 family.

## `sources/bpf-next/lib/crypto/tests/sha384_kunit.c`
- Purpose: minimal SHA-384/HMAC-SHA384 KUnit harness built entirely around the shared hash template.
- Important symbols/config: macro definitions bind SHA-384 and HMAC-SHA384 operations into `HASH_KUNIT_CASES`; only adds `benchmark_hash` beyond the template cases.
- Dependencies: `<crypto/sha2.h>`, `sha384-testvecs.h`, and `hash-test-template.h`.
- Integration role: registers a `kunit_suite` named `"sha384"` with shared init/exit hooks from the template.
- Risks/study notes: unlike SHA-256, there are no visible SHA-384-specific functional edge-case tests here; confidence is mostly inherited from the template and the implementation under test.

## `sources/bpf-next/lib/crypto/tests/sha3_kunit.c`
- Purpose: combines shared SHA3-256 template tests with direct one-shot SHA3/SHAKE regression tests, NIST vectors, multi-squeeze behavior tests, and guarded-buffer checks.
- Important symbols/config: only `HASH_*` macros are defined because there is no HMAC path here; hardcoded expected outputs for `sha3_224/256/384/512`, `shake128`, `shake256`; helpers `shake()` and `shake_init()` abstract algorithm choice.
- Dependencies: `<crypto/sha3.h>`, `sha3-testvecs.h`, shared template helpers (`test_buf`, seeded/random generators, benchmark), and KUnit.
- Integration role: extends beyond fixed digest checking into API semantics: repeated squeezing must equal one-shot output, variable input/output lengths up to 4096 are folded into consolidated SHA3-256 checks, and buffer-end sensitivity is probed.
- Risks/study notes: sample vectors are labeled as generated from OpenSSL and NIST examples are noted in comments, but this file embeds only final byte strings. `test_shake_with_guarded_bufs()` relies on `test_buf` tail placement rather than explicit guard-page allocation, so it is stronger for overlap/end-of-buffer behavior than for guaranteed page-fault detection.

## `sources/bpf-next/lib/crypto/tests/sha512-testvecs.h`
- Purpose: generated SHA-512 digest and HMAC test vectors.
- Important symbols: `hash_testvecs[]` with 64-byte digests, plus `hash_testvec_consolidated` and `hmac_testvec_consolidated`.
- Dependencies/integration: uses `SHA512_DIGEST_SIZE`; included by `sha512_kunit.c` for template-driven tests.
- Integration role: mirrors the SHA-256/384 structure, giving family-consistent coverage across boundary lengths and larger payloads.
- Risks/study notes: same generator/single-TU caveats apply. The explicit `511` and `513` lengths are useful for studying behavior around multi-block padding logic.

## `sources/bpf-next/lib/crypto/tests/sha512_kunit.c`
- Purpose: SHA-512/HMAC-SHA512 KUnit wrapper around the shared hash template.
- Important symbols/config: macro block selects SHA-512/HMAC entry points and context types; `hash_test_cases[]` contains template cases plus `benchmark_hash`.
- Dependencies: `<crypto/sha2.h>`, `sha512-testvecs.h`, `hash-test-template.h`.
- Integration role: registers suite `"sha512"` and reuses common suite init/exit.
- Risks/study notes: like SHA-384, no algorithm-specific tests are added in this TU; any optimized-path edge cases would need coverage elsewhere.

## `sources/bpf-next/lib/crypto/tests/sm3-testvecs.h`
- Purpose: generated SM3 digest vectors and a consolidated digest oracle.
- Important symbols: `hash_testvecs[]` and `hash_testvec_consolidated`; no HMAC consolidated vector is present in the visible file.
- Dependencies/integration: depends on `SM3_DIGEST_SIZE`; consumed by `sm3_kunit.c`.
- Integration role: supplies the shared hash template with the same progression of boundary-sensitive lengths used for the SHA-family headers.
- Risks/study notes: absence of HMAC symbols suggests the SM3 template instantiation here is hash-only. The generated-header naming pattern still assumes isolated inclusion.

## `sources/bpf-next/lib/crypto/tests/sm3_kunit.c`
- Purpose: SM3 KUnit harness using the shared hash template.
- Important symbols/config: `HASH`, `HASH_CTX`, `HASH_INIT/UPDATE/FINAL`; no HMAC macro block.
- Dependencies: `<crypto/sm3.h>`, `sm3-testvecs.h`, `hash-test-template.h`.
- Integration role: provides suite `"sm3"` with template tests plus `benchmark_hash`.
- Risks/study notes: copyright year is `2026`, unlike the nearby 2025 files. Visible coverage is template-only.

## `sources/bpf-next/lib/crypto/utils.c`
- Purpose: core XOR utility implementation backing higher-level crypto helpers.
- Important symbols: `__crypto_xor(u8 *dst, const u8 *src1, const u8 *src2, unsigned int len)`; exported via `EXPORT_SYMBOL_GPL`.
- Dependencies/configuration: behavior is specialized by `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` and `CONFIG_64BIT`; uses `get_unaligned`/`put_unaligned`, `__ffs`, and raw typed loads/stores when alignment permits.
- Integration role: provides the primitive behind `crypto_xor()` / `crypto_xor_cpy()` per the comment, with alias-safe semantics for `dst` overlapping either source.
- Risks/study notes: the non-unaligned path computes a relative alignment and peels bytes until aligned, then uses wider loads/stores. Study the `relalign` logic carefully; it is the guard that makes the typed dereferences legal on strict-alignment targets.

## `sources/bpf-next/lib/crypto/x86/aes-aesni.S`
- Purpose: x86 AES-NI implementation of AES-128/AES-256 key expansion plus single-block encrypt/decrypt.
- Important symbols: macros `_prefix_sum`, `_gen_round_key`, `_aes_expandkey_aesni`, `_aes_crypt_aesni`; exported entry points `aes128_expandkey_aesni`, `aes256_expandkey_aesni`, `aes_encrypt_aesni`, `aes_decrypt_aesni`. Read-only constants `.Lmask` and `.Lrcon` support SubBytes/rotation and RCON handling.
- Dependencies/configuration: built for both `__x86_64__` and `__i386__`; depends on Linux `SYM_FUNC_START/END`, `RET`, and AES-NI/SSE instructions.
- Integration role: assembly backend used by `x86/aes.h` when static CPU feature checks and FPU availability allow.
- Risks/study notes: AES-192 is intentionally unsupported in this fast path. Key expansion deliberately avoids `aeskeygenassist` in favor of `aesenclast`; that choice is documented and performance-motivated. The inverse-round-key generation mutates the round-key pointer backward, so callers must treat the output layout as an ABI contract.

## `sources/bpf-next/lib/crypto/x86/aes.h`
- Purpose: x86 arch-dispatch layer selecting AES-NI or generic AES implementations for key expansion and block operations.
- Important symbols/config: static key `have_aes`; wrappers `aes_preparekey_arch`, `aes_encrypt_arch`, `aes_decrypt_arch`, and init hook `aes_mod_init_arch`.
- Dependencies: `<asm/fpu/api.h>`, CPU feature test `X86_FEATURE_AES`, `irq_fpu_usable()`, `kernel_fpu_begin/end()`, generic AES helpers and key structs/types from surrounding code.
- Integration role: bridges generic lib/crypto AES code to the assembly routines in `aes-aesni.S`, while preserving a generic fallback and compatible expanded-key format.
- Risks/study notes: dispatch is gated both by CPU feature and FPU usability; callers in atomic/irq-hostile contexts may still take generic code even on AES-capable CPUs. AES-192 always falls back to generic expansion.

## `sources/bpf-next/lib/crypto/x86/blake2s-core.S`
- Purpose: SIMD backends for BLAKE2s compression: SSSE3 and AVX512 variants.
- Important symbols: `blake2s_compress_ssse3` and `blake2s_compress_avx512`; constants `.Liv`, `.Lror16`, `.Lror8`, `.Lsigma`, `.Lsigma2`.
- Dependencies/configuration: x86-64 calling convention only in visible code; uses SSSE3 byte shuffles and AVX512 rotate/ternary logic. The ABI comment states only the first three `blake2s_ctx` fields are touched.
- Integration role: low-level compression kernels dispatched from `x86/blake2s.h`.
- Risks/study notes: both functions update `ctx->t` internally by adding `inc` per block, so callers must supply the correct per-block increment semantics. The AVX512 version uses a different sigma table layout (`.Lsigma2`) to match vectorized permutation strategy.

## `sources/bpf-next/lib/crypto/x86/blake2s.h`
- Purpose: x86 dispatch wrapper for BLAKE2s compression choosing generic, SSSE3, or AVX512 implementations.
- Important symbols/config: static keys `blake2s_use_ssse3`, `blake2s_use_avx512`; `blake2s_compress()` wrapper; `blake2s_mod_init_arch()`.
- Dependencies: cpufeature helpers, SIMD/FPU APIs, `BLAKE2S_BLOCK_SIZE`, `SZ_4K`, and generic `blake2s_compress_generic`.
- Integration role: page-chunks long compression work so SIMD sections do not monopolize preemption-disabled regions; invokes assembly backends from `blake2s-core.S`.
- Risks/study notes: AVX512 enablement requires AVX, AVX2, AVX512F, AVX512VL, and xfeature availability. The wrapper processes at most one page worth of blocks per FPU section, which is a scheduling/latency design choice worth preserving.

## `sources/bpf-next/lib/crypto/x86/chacha-avx2-x86_64.S`
- Purpose: AVX2 ChaCha stream/block XOR backends processing 2, 4, or 8 blocks in parallel.
- Important symbols: `chacha_2block_xor_avx2`, `chacha_4block_xor_avx2`, `chacha_8block_xor_avx2`; constants `ROT8`, `ROT16`, `CTRINC`, `CTR2BL`, `CTR4BL`.
- Dependencies/configuration: x86-64 AVX2 ISA; uses lane shuffles, vector rotates via shuffle/shift, and partial-tail handling through stack scratch buffers.
- Integration role: high-throughput backend selected by `x86/chacha.h` when AVX2 is available; implements both full-block loops and partial-final-block XOR.
- Risks/study notes: tail handling copies residual bytes to a temporary aligned stack region, XORs there, then copies back; correctness depends on careful stack restoration. Study the 8-block function separately: it uses full-state transposition rather than the 2/4-block “matrix pair” approach.

## `sources/bpf-next/lib/crypto/x86/chacha-avx512vl-x86_64.S`
- Purpose: AVX-512VL/BW ChaCha XOR backends for 2, 4, and 8 blocks, largely mirroring the AVX2 structure but using newer rotate and masked-load/store instructions.
- Important symbols: `chacha_2block_xor_avx512vl`, `chacha_4block_xor_avx512vl`, `chacha_8block_xor_avx512vl`; constants `CTR2BL`, `CTR4BL`, `CTR8BL`.
- Dependencies/configuration: requires AVX-512VL and AVX-512BW in practice; uses `vprold`, `vpxord`, mask register `k1`, and masked byte moves for tails.
- Integration role: preferred SIMD backend in `x86/chacha.h` when feature checks pass, especially improving tail handling without stack bounce buffers in the 2/4-block paths.
- Risks/study notes: masked tail logic builds a mask with `shld`; this is compact but non-obvious. The 8-block path leverages extra registers (`ymm16`-`ymm31`), so it is tightly coupled to AVX-512 register availability.

## `sources/bpf-next/lib/crypto/x86/chacha-ssse3-x86_64.S`
- Purpose: SSSE3 ChaCha/HChaCha backend providing 1-block, 4-block, and HChaCha operations plus a reusable local permutation routine.
- Important symbols: local `chacha_permute`; exported `chacha_block_xor_ssse3`, `hchacha_block_ssse3`, `chacha_4block_xor_ssse3`; constants `ROT8`, `ROT16`, `CTRINC`.
- Dependencies/configuration: x86-64 SSSE3, Linux frame macros, partial-tail handling via aligned stack scratch similar to AVX2.
- Integration role: baseline SIMD backend for `x86/chacha.h`; also supplies the only visible optimized HChaCha implementation.
- Risks/study notes: `chacha_permute` consumes `%r8d` as round count, so callers must preload it carefully. The 4-block function transposes state with SSE unpack operations; this is the conceptual precursor to the wider AVX2/AVX512 versions.

## `sources/bpf-next/lib/crypto/x86/chacha.h`
- Purpose: x86 dispatch/orchestration layer for ChaCha and HChaCha.
- Important symbols/config: static keys `chacha_use_simd`, `chacha_use_avx2`, `chacha_use_avx512vl`; helpers `chacha_advance`, `chacha_dosimd`, `hchacha_block_arch`, `chacha_crypt_arch`, `chacha_mod_init_arch`.
- Dependencies: SIMD/FPU APIs, x86 feature probes, generic `chacha_crypt_generic`/`hchacha_block_generic`, and all assembly entry points declared here.
- Integration role: selects widest usable backend, breaks long work into `SZ_4K` chunks, updates `state->x[12]` block counter after each vector call, and falls back to generic code for very short inputs or no SIMD.
- Risks/study notes: `chacha_advance()` rounds partial lengths up to the number of blocks consumed, so counter advancement intentionally accounts for partial final blocks. The dispatch ladder prefers AVX512VL, then AVX2, then SSSE3; HChaCha only uses SSSE3 when SIMD is enabled.

## `sources/bpf-next/lib/crypto/x86/curve25519.h`
- Purpose: x86 optimized Curve25519/X25519 implementation using BMI2/ADX inline assembly for field arithmetic and scalar multiplication.
- Important symbols: field helpers `add_scalar`, `fadd`, `fsub`, `fmul`, `fmul2`, `fmul_scalar`, `fsqr`, `fsqr2`; constant-time helpers `eq_mask`, `gte_mask`, `cswap2`; ladder logic `montgomery_ladder`, `point_add_and_double`, `point_double`; encoding/inversion helpers `finv`, `store_felem`, `encode_point`; top-level dispatch `curve25519_arch`, `curve25519_base_arch`, and init hook `curve25519_mod_init_arch`.
- Dependencies/configuration: uses BMI2/ADX-friendly `mulx`, `adcx`, `adox`; static key `curve25519_use_bmi2_adx`; relies on generic fallbacks and external constants like `curve25519_base_point`.
- Integration role: supplies fast scalar multiplication both for arbitrary public points and the fixed basepoint, with generic fallback when CPU features are absent.
- Risks/study notes: this file is dense and security-critical. The field representation is 4 limbs of 64 bits with reduction mod `2^255-19`; many routines rely on bounded intermediates rather than generic big-int normalization after every step. The precomputed `table_ladder[]` supports the basepoint-specialized ladder; do not treat it as optional data.

## `sources/bpf-next/lib/crypto/x86/gf128hash.h`
- Purpose: x86 dispatch and key-preparation layer for GHASH and POLYVAL using PCLMULQDQ and optional AVX.
- Important symbols/config: static keys `have_pclmul`, `have_pclmul_avx`; declarations for `polyval_mul_pclmul`, `polyval_mul_pclmul_avx`, `ghash_blocks_pclmul`, `polyval_blocks_pclmul_avx`; wrappers `polyval_preparekey_arch`, `ghash_mul_arch`, `polyval_mul_arch`, `ghash_blocks_arch`, `polyval_blocks_arch`, `gf128hash_mod_init_arch`.
- Dependencies: FPU API, x86 CPU features, generic `polyval_*` and `ghash_*` helpers, `irq_fpu_usable()`.
- Integration role: prepares precomputed `h_powers`, dispatches single-block multiply and multi-block processing, and chunks block loops at 4 KiB for rescheduling.
- Risks/study notes: AVX use is gated only by `X86_FEATURE_AVX` in visible code, not by explicit `cpu_has_xfeatures()` as in some neighboring files. That may be deliberate if higher-level enablement guarantees state support, but it is a good point to verify in surrounding code.

## `sources/bpf-next/lib/crypto/x86/ghash-pclmul.S`
- Purpose: PCLMULQDQ implementation of GF(2^128) multiply and GHASH block processing.
- Important symbols: local `__clmul_gf128mul_ble`; exported `polyval_mul_pclmul` and `ghash_blocks_pclmul`; byte-swap mask `.Lbswap_mask`.
- Dependencies/configuration: x86 PCLMULQDQ and SSE registers; Linux frame/linkage macros.
- Integration role: provides the non-AVX multiply primitive used by `gf128hash.h` for POLYVAL multiplication and GHASH streaming. `ghash_blocks_pclmul` byte-swaps each input block before XOR/multiply, matching GHASH bit/byte ordering.
- Risks/study notes: the local multiply helper expects the key already transformed as “hash_key << 1 mod poly” per comment; callers must maintain that contract. The same multiply core is reused for POLYVAL and GHASH, with endian adjustment happening at the block-processing layer.

## `sources/bpf-next/lib/crypto/x86/nh-avx2.S`
- Purpose: AVX2 implementation of the NH universal hash over four passes.
- Important symbols: macro `_nh_2xstride`; function `nh_avx2`; accumulators `PASS0_SUMS`..`PASS3_SUMS`.
- Dependencies/configuration: AVX2, 64-byte main loop unrolling, assumption from comment that `message_len % 16 == 0`.
- Integration role: chosen by `x86/nh.h` for sufficiently large messages on AVX2-capable CPUs; computes all NH passes in parallel and writes four 64-bit little-endian sums.
- Risks/study notes: final horizontal reduction is vector-lane-heavy and easy to break during refactors. The last partial stride path zeroes upper halves by using XMM moves into YMM regs, which is subtle but intentional.

## `sources/bpf-next/lib/crypto/x86/nh-sse2.S`
- Purpose: SSE2 implementation of NH, used as the baseline x86_64 SIMD backend.
- Important symbols: macro `_nh_stride`; function `nh_sse2`; four pass accumulators mirroring the AVX2 version.
- Dependencies/configuration: SSE2 only; message length still guaranteed to be a multiple of 16 bytes.
- Integration role: fallback SIMD NH path when AVX2 is unavailable but SSE2 is present; keeps the same four-pass output format as `nh_avx2`.
- Risks/study notes: the rotating reuse of `K0`..`K3` across `_nh_stride` invocations is compact but harder to audit than the AVX2 version. Tail handling is simpler because the caller only enters this path for message lengths already aligned to strides.

## `sources/bpf-next/lib/crypto/x86/nh.h`
- Purpose: x86 NH dispatch wrapper.
- Important symbols/config: static keys `have_sse2`, `have_avx2`; entry points `nh_sse2`, `nh_avx2`; wrapper `nh_arch`; init hook `nh_mod_init_arch`.
- Dependencies: FPU API, x86 feature checks, `cpu_has_xfeatures()` for AVX2, and the surrounding generic NH implementation contract.
- Integration role: selects SIMD NH only for `message_len >= 64` and when FPU/SIMD use is safe, otherwise returns `false` so higher-level code can fall back.
- Risks/study notes: unlike many wrappers here, `nh_arch()` returns a `bool` rather than directly invoking generic code on failure, so callers must honor that API. AVX2 is enabled only when both hardware support and xstate availability are confirmed.
