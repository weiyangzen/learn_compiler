## `sources/bpf-next/lib/crypto/s390/chacha-s390.S`
- Purpose: s390 vector-accelerated ChaCha20 assembly, exporting `chacha20_vx_4x()` for 4 blocks and `chacha20_vx()` for larger streams.
- Important symbols: local `sigma` table holds constants, counter increments, byte-swap permutation, and pre-smashed sigma words; both functions use vector registers heavily and end with `BR_EX %r14`.
- Dependencies/integration: kernel assembly helpers from `<linux/linkage.h>`, `<asm/nospec-insn.h>`, `<asm/fpu-insn.h>`; called from the C wrapper in `chacha.h` while the caller manages vector/FPU state.
- Risks: hard-coded 20 rounds only; `chacha20_vx()` rejects `<= 64` byte inputs via C wrapper; tail paths spill keystream to stack and byte-copy remainder; counter progression is manual and easy to audit incorrectly.
- Study notes: `chacha20_vx_4x()` computes four blocks, transposes lanes, byte-permutes to output order, XORs with input, then handles partial blocks; `chacha20_vx()` processes 6 blocks per outer loop and falls back to the 4x entry for short lengths.

## `sources/bpf-next/lib/crypto/s390/chacha-s390.h`
- Purpose: minimal arch header declaring `chacha20_vx()`.
- Important symbols: single prototype `void chacha20_vx(u8 *out, const u8 *inp, size_t len, const u32 *key, const u32 *counter);`.
- Dependencies/integration: consumed by `lib/crypto/s390/chacha.h`; relies on kernel integer types from the including translation unit.
- Risks: no feature guards or ABI comments here, so correctness depends on callers respecting the assembly contract.
- Study notes: this file is just the C/asm boundary.

## `sources/bpf-next/lib/crypto/s390/chacha.h`
- Purpose: s390-specific ChaCha dispatch layer wiring generic library code to the vectorized backend.
- Important symbols/config: `hchacha_block_arch` is forced to `hchacha_block_generic`; `chacha_crypt_arch()` chooses generic vs vector path based on `bytes`, `nrounds`, and `cpu_has_vx()`.
- Dependencies/integration: includes CPU feature checks, FPU helpers, and `chacha-s390.h`; wraps `chacha20_vx()` with `kernel_fpu_begin()/end()` using `KERNEL_VXR`.
- Risks: vector path only supports ChaCha20 and more than one block; state counter is advanced with `round_up(bytes, CHACHA_BLOCK_SIZE) / CHACHA_BLOCK_SIZE`, so callers depend on exact byte-count semantics.
- Study notes: this is the policy layer; assembly does the work, generic code handles unsupported cases.

## `sources/bpf-next/lib/crypto/s390/gf128hash.h`
- Purpose: s390 GHASH acceleration using CPACF `KIMD_GHASH`, with generic fallback.
- Important symbols/config: static key `have_cpacf_ghash`; `ghash_preparekey_arch()`, `ghash_blocks_arch()`, `gf128hash_mod_init_arch()`.
- Dependencies/integration: depends on `<asm/cpacf.h>`, CPU feature probing, and generic helpers `ghash_key_to_polyval()`, `polyval_acc_to_ghash()`, `ghash_acc_to_polyval()`, `ghash_blocks_generic()`.
- Risks: accelerated path requires format conversion between POLYVAL and GHASH conventions and temporary combined `{acc,key}` buffer; bugs would be endian/layout sensitive.
- Study notes: key prep stores both fallback-friendly POLYVAL form and raw GHASH form so runtime dispatch is cheap.

## `sources/bpf-next/lib/crypto/s390/sha1.h`
- Purpose: s390 SHA-1 block compression dispatch via CPACF.
- Important symbols/config: static key `have_cpacf_sha1`; `sha1_blocks()` chooses `cpacf_kimd(CPACF_KIMD_SHA_1, ...)` or `sha1_blocks_generic()`.
- Dependencies/integration: included from generic `lib/crypto/sha1.c` when `CONFIG_CRYPTO_LIB_SHA1_ARCH` is enabled; init hook is `sha1_mod_init_arch()`.
- Risks: assumes `sha1_block_state` layout matches CPACF expectations; no partial-block handling here, only full blocks.
- Study notes: runtime gating uses both `S390_CPU_FEATURE_MSA` and CPACF function query.

## `sources/bpf-next/lib/crypto/s390/sha256.h`
- Purpose: s390 SHA-256/SHA-224 block compression dispatch via CPACF.
- Important symbols/config: static key `have_cpacf_sha256`; `sha256_blocks()` and `sha256_mod_init_arch()`.
- Dependencies/integration: plugs into generic `sha256.c` via `#include "sha256.h"` under arch config.
- Risks: only full-block transform is accelerated; initialization and finalization stay generic, so state layout compatibility matters.
- Study notes: the same block function services SHA-224 and SHA-256 because IV/digest truncation differ only in generic code.

## `sources/bpf-next/lib/crypto/s390/sha3.h`
- Purpose: s390 SHA-3/SHAKE acceleration using CPACF `KIMD` and `KLMD`, with generic fallback and fast one-shot helpers.
- Important symbols/config: static keys `have_sha3` and `have_sha3_init_optim`; functions `sha3_absorb_blocks()`, `sha3_keccakf()`, `s390_sha3()`, `sha3_*_arch()`, `sha3_mod_init_arch()`.
- Dependencies/integration: used by generic `sha3.c`; relies on CPACF function availability, facility 86 for optimized initialization, and KMSAN unpoisoning.
- Risks: enablement is all-or-nothing across eight queried SHA-3 functions; mixed hardware support emits a warning; one-shot path depends on CPACF state initialization semantics.
- Study notes: `KIMD` is used for absorb/permutation, while `KLMD` supports whole-message hashing and optional “no initialization / data unit” optimization.

## `sources/bpf-next/lib/crypto/s390/sha512.h`
- Purpose: s390 SHA-512/SHA-384 block compression dispatch via CPACF.
- Important symbols/config: static key `have_cpacf_sha512`; `sha512_blocks()` and `sha512_mod_init_arch()`.
- Dependencies/integration: included into generic `sha512.c` when the arch option is enabled.
- Risks: same layout/ABI assumptions as the other CPACF hash shims; only full-block compression is accelerated.
- Study notes: SHA-384 rides on the SHA-512 compression function with different IV/output size.

## `sources/bpf-next/lib/crypto/sha1.c`
- Purpose: generic SHA-1 and HMAC-SHA1 library implementation with optional arch block override and FIPS self-test.
- Important symbols: `sha1_block_generic()`, `sha1_blocks_generic()`, `sha1_init/update/final()`, one-shot `sha1()`, HMAC prepare/init/final helpers, and `sha1_mod_init()`.
- Dependencies/integration: pulls in `crypto/sha1.h`, `crypto/hmac.h`, unaligned access helpers, optional arch `sha1.h`, and `fips.h`; exports GPL symbols for library consumers.
- Risks: macro-heavy round code is performance-tuned and architecture-sensitive; finalization writes length via type-punned `__be64 *`; HMAC outer-final path depends on exact padding construction.
- Study notes: the arch hook replaces only `sha1_blocks`; buffering, padding, zeroization, and FIPS validation remain centralized here.

## `sources/bpf-next/lib/crypto/sha256.c`
- Purpose: generic SHA-224/SHA-256 and HMAC variants, plus optional dual-finalization fast path and FIPS self-test.
- Important symbols: `sha256_block_generic()`, `sha256_blocks_generic()`, `__sha256_update/final()`, `sha224_*`, `sha256_*`, `sha256_finup_2x()`, HMAC key prep/init/final helpers, `sha256_mod_init()`.
- Dependencies/integration: optional arch override via `sha256.h`; uses `__DISABLE_EXPORTS` to strip advanced features in pre-boot builds; exports public library entry points.
- Risks: `sha256_finup_2x_arch()` is optional and falls back silently; padding and digest truncation are shared between SHA-224 and SHA-256, so regressions affect both; heavy reliance on exact `sha256_block_state` layout.
- Study notes: the code cleanly separates compression, streaming buffer management, one-shot helpers, and HMAC precomputation.

## `sources/bpf-next/lib/crypto/sha3.c`
- Purpose: generic SHA-3 and SHAKE sponge implementation with optional arch overrides and FIPS self-test.
- Important symbols: `sha3_keccakf_one_round_generic()`, `sha3_keccakf_generic()`, `sha3_absorb_blocks_generic()`, `__sha3_update()`, `sha3_final()`, `shake_squeeze()`, `sha3_{224,256,384,512}()`, `shake{128,256}()`.
- Dependencies/integration: includes optional arch `sha3.h`; uses `crypto_xor`, endian helpers, and `fips.h`.
- Risks: state mutates across absorb and squeeze phases with `absorb_offset`/`squeeze_offset` invariants; endian conversions around `state.words` vs `state.native_words` are easy to misunderstand.
- Study notes: generic code exposes three extension points: block absorb, permutation, and one-shot fixed-output functions.

## `sources/bpf-next/lib/crypto/sha512.c`
- Purpose: generic SHA-384/SHA-512 and HMAC variants with optional arch block override and FIPS self-test.
- Important symbols: `sha512_block_generic()`, `sha512_blocks_generic()`, `__sha512_update/final()`, `sha384_*`, `sha512_*`, HMAC helpers, `sha512_mod_init()`.
- Dependencies/integration: optional `sha512.h` arch include; uses `check_add_overflow()` to maintain split high/low byte counters for 128-bit bitcount.
- Risks: counter maintenance spans `bytecount_lo` and `bytecount_hi`; HMAC finalization writes only the low 32 bits of the padded outer length field, which is correct for the fixed small outer message but worth noting.
- Study notes: unlike SHA-256, the message schedule is a 16-word rolling buffer inside the compression function.

## `sources/bpf-next/lib/crypto/simd.c`
- Purpose: test utility exposing a per-CPU flag to disable crypto SIMD paths during testing.
- Important symbols: `DEFINE_PER_CPU(bool, crypto_simd_disabled_for_test)` and `EXPORT_PER_CPU_SYMBOL_GPL`.
- Dependencies/integration: includes `<crypto/internal/simd.h>`; likely read by crypto SIMD dispatch code elsewhere.
- Risks: only a flag definition is visible here; semantics depend on external consumers.
- Study notes: this is infrastructure for negative-path testing rather than an algorithm implementation.

## `sources/bpf-next/lib/crypto/sm3.c`
- Purpose: generic SM3 hash implementation with optional arch block override.
- Important symbols: `sm3_block_generic()`, `sm3_blocks_generic()`, `sm3_init/update/final()`, one-shot `sm3()`, and optional `sm3_mod_init()`.
- Dependencies/integration: includes `<crypto/sm3.h>`, optional arch `sm3.h`, unaligned helpers, and exports GPL symbols.
- Risks: compression is fully macro-unrolled and relies on a rolling 16-word schedule buffer; endian/padding logic mirrors SHA-family patterns and must stay exact.
- Study notes: the file is structurally parallel to the SHA implementations, which makes arch hook behavior easy to compare.

## `sources/bpf-next/lib/crypto/sparc/aes.h`
- Purpose: SPARC64 AES dispatch and key-preparation layer using crypto opcodes when available.
- Important symbols/config: static key `have_aes_opcodes`; exported asm entry points; `aes_preparekey_arch()`, `aes_encrypt_arch()`, `aes_decrypt_arch()`, `aes_mod_init_arch()`.
- Dependencies/integration: depends on SPARC crypto capability bits (`HWCAP_SPARC_CRYPTO`, `CFR_AES`), generic AES expand/encrypt/decrypt helpers, and the asm functions in `aes_asm.S`.
- Risks: opcode path requires 4-byte alignment, using bounce buffers otherwise; inverse key schedule storage is intentionally skipped on the accelerated path, so callers must not assume `inv_k` was populated.
- Study notes: the arch layer abstracts both single-block AES and mode helpers over one round-key layout used by both encrypt and decrypt asm.

## `sources/bpf-next/lib/crypto/sparc/aes_asm.S`
- Purpose: SPARC64 assembly backend for AES key expansion and ECB/CBC/CTR encrypt/decrypt for 128/192/256-bit keys.
- Important symbols: many round macros (`ENCRYPT_*`, `DECRYPT_*`), key expansion entry `aes_sparc64_key_expand`, per-key-size block functions, key preloading helpers, and mode helpers like `aes_sparc64_ecb_encrypt_128`.
- Dependencies/integration: relies on SPARC VIS/AES opcode macros from `<asm/opcodes.h>` and `<asm/visasm.h>`; C wrappers in `aes.h` export and dispatch to these routines.
- Risks: highly ABI- and register-layout-sensitive; mode routines assume block-aligned lengths and exact IV/key pointer conventions; CTR carry propagation is hand-coded and easy to audit incorrectly.
- Study notes: assembly is organized in layers: reusable round macros, key expansion, single-block primitives, key-load helpers, then multi-block mode helpers.

## `sources/bpf-next/lib/crypto/sparc/sha1.h`
- Purpose: SPARC64 SHA-1 block compression dispatch using crypto opcodes.
- Important symbols/config: static key `have_sha1_opcodes`; `sha1_blocks()` and `sha1_mod_init_arch()`.
- Dependencies/integration: hooks into generic `sha1.c`; probes `HWCAP_SPARC_CRYPTO` and `CFR_SHA1`.
- Risks: accelerated transform assumes the asm function can handle the provided state/data layout; logging on enablement is visible side effect.
- Study notes: this follows the same pattern as the s390 and other SPARC hash shim headers, but uses SPARC opcode probing instead of CPACF queries.

## `sources/bpf-next/lib/crypto/sparc/sha1_asm.S`
- Purpose: SPARC64 SHA-1 compression routine using the `SHA1` opcode sequence.
- Important symbols: single exported entry `sha1_sparc64_transform`.
- Dependencies/integration: called through `sha1_blocks()` in the SPARC header; uses aligned and unaligned input paths via `alignaddr`/`faligndata`.
- Risks: correctness depends on VIS register conventions and the unaligned path reconstructing block words exactly; only full blocks are supported.
- Study notes: the transform loads the digest into FP regs once, loops over blocks, then stores it back at the end.

## `sources/bpf-next/lib/crypto/sparc/sha256.h`
- Purpose: SPARC64 SHA-224/SHA-256 block compression dispatch using SHA256 opcodes.
- Important symbols/config: static key `have_sha256_opcodes`; `sha256_blocks()` and `sha256_mod_init_arch()`.
- Dependencies/integration: plugs into `sha256.c`; probes `CFR_SHA256`.
- Risks: same state-layout and full-block-only assumptions as other arch block shims.
- Study notes: one block transform serves both SHA-224 and SHA-256.

## `sources/bpf-next/lib/crypto/sparc/sha256_asm.S`
- Purpose: SPARC64 SHA-256 compression routine using the `SHA256` opcode.
- Important symbols: exported `sha256_sparc64_transform`.
- Dependencies/integration: invoked through the header shim; supports aligned and unaligned input loading.
- Risks: unaligned path uses `faligndata` reconstruction and must preserve message word ordering exactly; only compression is implemented here.
- Study notes: structure mirrors the SHA-1 asm closely, which helps comparative review.

## `sources/bpf-next/lib/crypto/sparc/sha512.h`
- Purpose: SPARC64 SHA-384/SHA-512 block compression dispatch using SHA512 opcodes.
- Important symbols/config: static key `have_sha512_opcodes`; `sha512_blocks()` and `sha512_mod_init_arch()`.
- Dependencies/integration: plugs into `sha512.c`; probes `CFR_SHA512`.
- Risks: same runtime gating and state compatibility assumptions as the other SPARC hash shims.
- Study notes: SHA-384 rides on the same transform path with a different IV and digest truncation upstream.

## `sources/bpf-next/lib/crypto/sparc/sha512_asm.S`
- Purpose: SPARC64 SHA-512 compression routine using the `SHA512` opcode.
- Important symbols: exported `sha512_sparc64_transform`.
- Dependencies/integration: called from `sha512_blocks()`; handles aligned and unaligned input via `alignaddr` and `faligndata`.
- Risks: larger 128-byte block path increases register pressure and makes the unaligned path more delicate; only full-block compression is implemented.
- Study notes: it is the SHA-512 analogue of the SHA-1/SHA-256 asm files, with wider state/message loads.

## `sources/bpf-next/lib/crypto/tests/Kconfig`
- Purpose: Kconfig menu entries for crypto-library KUnit tests and optional benchmarks.
- Important symbols/config: per-algorithm `CRYPTO_LIB_*_KUNIT_TEST` options, `CRYPTO_LIB_ENABLE_ALL_FOR_KUNIT`, internal visibility flag `CRYPTO_LIB_BENCHMARK_VISIBLE`, and benchmark toggle `CRYPTO_LIB_BENCHMARK`.
- Dependencies/integration: test options depend on `KUNIT` and the corresponding crypto library option; some select benchmark visibility rather than benchmarks directly.
- Risks: enabling `CRYPTO_LIB_ENABLE_ALL_FOR_KUNIT` forces broad crypto code build coverage; benchmark option increases runtime and log volume.
- Study notes: naming preserves existing subsystem conventions, e.g. one SHA256 option covers SHA-224 too.

## `sources/bpf-next/lib/crypto/tests/Makefile`
- Purpose: build map from Kconfig test options to KUnit object files.
- Important symbols/config: `obj-$(CONFIG_...) += ...` entries for each suite.
- Dependencies/integration: pairs directly with `tests/Kconfig`; SHA-224 and SHA-384 tests are built under SHA256/SHA512 suite options respectively.
- Risks: missing or mismatched object names would silently drop test coverage at build time.
- Study notes: this file is the authoritative manifest of test translation units in the subset.

## `sources/bpf-next/lib/crypto/tests/aes-cmac-testvecs.h`
- Purpose: generated deterministic AES-CMAC digest vectors for many message lengths plus a consolidated digest.
- Important symbols: `hash_testvecs[]` and `hash_testvec_consolidated`.
- Dependencies/integration: consumed by `aes_cbc_macs_kunit.c` via the generic hash test template.
- Risks: generated-data file has no self-description beyond the generation comment; test meaning depends on template conventions.
- Study notes: the length coverage intentionally hits boundaries around 16-byte AES blocks and larger streaming sizes.

## `sources/bpf-next/lib/crypto/tests/aes_cbc_macs_kunit.c`
- Purpose: KUnit suite for AES-CMAC, AES-XCBC-MAC, and AES-CBC-MAC correctness plus optional benchmarking.
- Important symbols: suite init/exit, template adapters `aes_cmac_*withtestkey`, explicit RFC tests `test_aes_cmac_rfc4493`, `test_aes_xcbcmac_rfc3566`, `test_aes_cbcmac_rfc3610`.
- Dependencies/integration: depends on `<crypto/aes-cbc-macs.h>`, generated CMAC vectors, and `hash-test-template.h`; exports as KUnit suite `aes_cbc_macs`.
- Risks: suite init seeds a fixed derived test key via helper randomness; correctness of broad CMAC coverage depends partly on shared template behavior not shown here.
- Study notes: XCBC-MAC testing is intentionally minimal because only key setup differs from CMAC; CBC-MAC test checks both trailing-zero insensitivity up to block boundary and incremental updates.

## `sources/bpf-next/lib/crypto/tests/blake2b-testvecs.h`
- Purpose: generated BLAKE2b digest vectors for many input lengths, plus consolidated outputs for unkeyed and keyed sweeps.
- Important symbols: `hash_testvecs[]`, `hash_testvec_consolidated`, `blake2b_keyed_testvec_consolidated`.
- Dependencies/integration: used by `blake2b_kunit.c`.
- Risks: keyed consolidated vector validates a cross-product test pattern rather than a standard published vector, so its meaning is local to the suite.
- Study notes: vector set stresses many boundary lengths around the 128-byte BLAKE2b block size.

## `sources/bpf-next/lib/crypto/tests/blake2b_kunit.c`
- Purpose: KUnit suite for BLAKE2b correctness across fixed-output hash mode and all key/output length combinations.
- Important symbols: template adapters `blake2b_default`, `blake2b_init_default`; custom tests for all key/hash lengths and guarded key/output buffers.
- Dependencies/integration: includes `<crypto/blake2b.h>`, generated vectors, and `hash-test-template.h`; suite name is `blake2b`.
- Risks: guarded-buffer tests depend on the hidden template buffer layout and are aimed at bounds/alignment issues rather than algorithm math alone.
- Study notes: the “all key and hash lengths” test hashes every produced digest into a consolidated checksum, which is an efficient high-coverage oracle.

## `sources/bpf-next/lib/crypto/tests/blake2s-testvecs.h`
- Purpose: generated BLAKE2s digest vectors for many input lengths, plus consolidated unkeyed and keyed checksums.
- Important symbols: `hash_testvecs[]`, `hash_testvec_consolidated`, `blake2s_keyed_testvec_consolidated`.
- Dependencies/integration: consumed by `blake2s_kunit.c`.
- Risks: same generated-data caveat as the BLAKE2b vector file.
- Study notes: lengths cluster around the 64-byte BLAKE2s block boundary.

## `sources/bpf-next/lib/crypto/tests/blake2s_kunit.c`
- Purpose: KUnit suite for BLAKE2s correctness in fixed unkeyed mode and across all key/output length combinations.
- Important symbols: template adapters `blake2s_default`, `blake2s_init_default`; tests for exhaustive key/hash lengths and guarded key/output buffers.
- Dependencies/integration: includes `<crypto/blake2s.h>`, generated vectors, and `hash-test-template.h`; suite name is `blake2s`.
- Risks: as with BLAKE2b, memory-boundary testing assumes the surrounding test buffer infrastructure is correct.
- Study notes: structure intentionally mirrors the BLAKE2b suite, making it useful for cross-review of API parity and edge-case coverage.
