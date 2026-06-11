## `sources/bpf-next/crypto/fcrypt.c`
- Purpose: registers the legacy `fcrypt` 64-bit block cipher (`crypto_alg fcrypt_alg`) with 8-byte keys and 8-byte blocks. The implementation is a 16-round Feistel network driven by four fixed S-box tables and a per-round 32-bit schedule in `struct fcrypt_ctx`.
- Important symbols: `F_ENCRYPT` does the round function by XORing S-box lookups derived from `sched ^ R`; `fcrypt_encrypt()` and `fcrypt_decrypt()` are fully unrolled; `fcrypt_setkey()` strips parity bits from each of 8 key bytes, packs 56 effective bits, and rotates by 11 bits per round using `ror56`/`ror56_64`.
- Dependencies/integration: uses the kernel cipher API via `crypto_tfm`, `crypto_register_alg()`, and big-endian helpers (`cpu_to_be32`, `__be32`). The implementation is self-contained aside from registration plumbing.
- Risks/study notes: key length is fixed but `fcrypt_setkey()` does not validate `keylen` itself, so correctness depends on crypto API enforcement. The round schedule and S-box layout are the core study targets; the code is optimized for simplicity/unrolling rather than maintainability.

## `sources/bpf-next/crypto/fips.c`
- Purpose: provides kernel-global FIPS mode state and a failure notifier path. `fips_enabled` is exported, boot-configurable via `fips=` kernel cmdline, and exposed under `/proc/sys/crypto/`.
- Important symbols/configuration: `fips_enable()` parses `fips=0|1`; `FIPS_MODULE_NAME` comes from `CONFIG_CRYPTO_FIPS_NAME`; `FIPS_MODULE_VERSION` uses either `CONFIG_CRYPTO_FIPS_VERSION` or `UTS_RELEASE`; `fips_fail_notif_chain` and `fips_fail_notify()` provide an atomic notifier hook for crypto failures only when FIPS mode is active.
- Dependencies/integration: depends on sysctl registration, notifier infrastructure, and generated kernel release headers. Other crypto code can gate behavior on `fips_enabled` or subscribe to `fips_fail_notif_chain`.
- Risks/study notes: this file is policy/state plumbing, not cryptography. Study how FIPS behavior propagates: many other files in this group branch on `fips_enabled` for stricter key checks, self-test panics, or health-test handling.

## `sources/bpf-next/crypto/gcm.c`
- Purpose: implements GCM AEAD plus RFC 4106 and RFC 4543 wrappers as crypto templates. It composes an underlying CTR skcipher with GHASH/`ghash-lib`, building template instances like `gcm(cipher)`, `rfc4106(gcm)`, and `rfc4543(gcm)`.
- Important symbols: `crypto_gcm_ctx` holds child CTR transform and precomputed GHASH key; `crypto_gcm_setkey()` derives GHASH subkey `H` by encrypting a zero block with CTR child; `gcm_hash()` computes GHASH over AAD, ciphertext, and length block; `crypto_gcm_encrypt()`/`decrypt()` stage request-private scatterlists and synthesize/verify tags. RFC wrappers split key material into nonce suffix plus child key and rewrite IV/AAD layout.
- Dependencies/integration: heavy use of AEAD/skcipher spawn APIs, scatterwalk helpers, async callbacks, and GHASH library primitives. `crypto_gcm_create_common()` validates that the spawned cipher is `ctr(...)` with 16-byte IV and stream-style blocksize 1.
- Risks/study notes: correctness depends on precise scatterlist forwarding/chaining, authsize checks, and request-context alignment. RFC 4106/4543 wrappers are worth studying for ESP-style AAD/IV transformations; they do not reimplement GCM, they adapt wire-format expectations onto a child AEAD.

## `sources/bpf-next/crypto/geniv.c`
- Purpose: shared helper code for AEAD IV-generator wrappers such as `seqiv`. It allocates template instances that wrap a child AEAD and forwards key/authsize operations.
- Important symbols: `aead_geniv_alloc()` grabs a child AEAD, validates `ivsize >= sizeof(u64)`, and fills generic instance metadata; `aead_init_geniv()` seeds `ctx->salt` using `crypto_stdrng_get_bytes()`, spawns the child AEAD, and sizes the request context as child reqsize plus an extra `aead_request`.
- Dependencies/integration: depends on internal geniv and RNG APIs plus AEAD spawn helpers. This is infrastructure code used by IV-generator templates defined elsewhere.
- Risks/study notes: it assumes child IV size large enough for generator metadata and leaves actual IV-generation policy to higher-level wrappers. When reading related code, track how `struct aead_geniv_ctx` is defined in headers not shown here.

## `sources/bpf-next/crypto/hash.h`
- Purpose: local internal header for crypto hash frontend glue.
- Important symbols: declares `crypto_shash_type` and `hash_prepare_alg(struct hash_alg_common *alg)`, and includes both `<crypto/internal/hash.h>` and local `"internal.h"`.
- Dependencies/integration: this header bridges generic crypto internals with hash-specific registration logic. It is probably included by hash frontend implementation files not shown here.
- Risks/study notes: almost no logic here; the main value is identifying exported internal entry points used to prepare hash algorithms before registration.

## `sources/bpf-next/crypto/hctr2.c`
- Purpose: implements HCTR2 as a length-preserving skcipher template. It composes a block cipher plus `xctr(blockcipher)` and POLYVAL to provide `hctr2(blockcipher)` and `hctr2_base(xctr_name, polyval_name)`.
- Important symbols: `hctr2_tfm_ctx` stores spawned blockcipher/XCTR handles, precomputed POLYVAL key, tweak-length hash prefixes, and `L = E_K(1)`; `hctr2_hash_tweaklens()` precomputes the initial POLYVAL state for the only supported tweak size (`TWEAK_SIZE = 32`); `hctr2_crypt()` implements the HCTR2 transform over the first block and bulk part, then uses child XCTR for the remaining bytes.
- Dependencies/integration: depends on `crypto/internal/cipher.h`, `crypto/internal/skcipher.h`, scatterwalk/sg iterators, and POLYVAL helpers. Template creation validates that the spawned skcipher is `xctr(...)` and that the underlying block cipher has 16-byte blocks.
- Risks/study notes: request layout is subtle because `struct hctr2_request_ctx` overlays POLYVAL context and skcipher request state in a union and reqsize is computed manually. Length-preserving modes are easy to break on edge conditions; note the explicit minimum-length check and the special handling of a partial final block via POLYVAL padding.

## `sources/bpf-next/crypto/hmac.c`
- Purpose: implements HMAC as both shash and ahash templates over arbitrary unkeyed hash algorithms. It exports `hmac` and `hmac-shash` templates.
- Important symbols: `hmac_setkey()` and `hmac_setkey_ahash()` build inner/outer pads, hash oversized keys down to digest size, and pre-export initialized inner and outer hash states into `pads[]`; `hmac_finup()` and `hmac_finup_ahash()` perform inner hash finalization followed by outer hash over the inner digest. FIPS mode rejects keys shorter than 112 bits.
- Dependencies/integration: builds on spawn helpers for shash/ahash, import/export state APIs, fallback ahash handling (`crypto_ahash_fb()`), and generic template registration. Underlying algorithms must not themselves require keys.
- Risks/study notes: this file is mostly about state reuse and API adaptation, not HMAC math. Pay attention to `statesize`/`blocksize` assumptions, `export_core`/`import_core` support masking, and async completion path in `hmac_finup_done()`.

## `sources/bpf-next/crypto/internal.h`
- Purpose: central internal crypto API header shared by frontend implementations. It defines `struct crypto_type`, larval/test infrastructure, and many internal allocation/registration helpers.
- Important symbols: `struct crypto_larval` models placeholder algorithms awaiting resolution/testing; `struct crypto_type` is the frontend vtable for cipher/hash/kpp/etc. type-specific behavior; helpers such as `crypto_find_alg()`, `crypto_alloc_tfm_node()`, `crypto_mod_get()`, and `crypto_notify()` define the internal object lifecycle.
- Dependencies/integration: this is core plumbing used by many files in this group (`hash.h`, `kpp.c`, etc.). It also exposes boot-test gating via `crypto_boot_test_finished()` using a static key when selftests are built in.
- Risks/study notes: this header is architecture for the crypto subsystem, not algorithm code. Study `crypto_type` fields carefully; they explain why files like `kpp.c` mostly fill a type descriptor and let shared allocation code do the rest.

## `sources/bpf-next/crypto/jitterentropy-kcapi.c`
- Purpose: kernel-crypto-API wrapper around the standalone jitterentropy collector. It exposes a registered RNG algorithm named `jitterentropy_rng`.
- Important symbols: allocator/free helpers (`jent_kvzalloc`, `jent_zalloc`, etc.) and timing/conditioning hooks (`jent_get_nstime`, `jent_hash_time`, `jent_read_random_block`) supply the platform interface expected by the standalone core; `jent_kcapi_init()` allocates `rand_data` with SHA3-256 conditioning; `jent_kcapi_random()` maps core return codes to kernel errors and escalates permanent failures to `panic()` in FIPS mode.
- Dependencies/integration: depends on SHA3, internal RNG registration, `jitterentropy.h`, mutex protection, and optional test-interface hooks. Module init runs `jent_entropy_init()` once as a startup validation before `crypto_register_rng()`.
- Risks/study notes: the split between this file and `jitterentropy.c` is important: this file is kernel adaptation and policy, while the entropy logic lives elsewhere. FIPS handling is severe by design: permanent health-test failure can panic the kernel.

## `sources/bpf-next/crypto/jitterentropy-testing.c`
- Purpose: debug/test interface for exposing raw high-resolution timing samples from the jitter RNG through `debugfs`.
- Important symbols: `struct jent_testing` is a ring buffer plus enable/boot-test state; `jent_testing_store()` accepts samples when runtime testing is enabled or boot sampling is active; `jent_testing_extract_user()` batches up to 125 `u64` samples per copy-to-user cycle; `jent_raw_hires_entropy_store()` is the exported producer hook used by timing collection.
- Dependencies/integration: depends on `debugfs`, wait queues, spinlocks, atomics, and `jitterentropy.h`. The boot-time behavior is controlled by module parameter `boot_raw_hires_test`.
- Risks/study notes: this is instrumentation, not entropy generation. Concurrency and state transitions matter more than crypto: boot-mode collection disables itself once the ring buffer is filled, and runtime collection can be toggled indirectly through read paths.

## `sources/bpf-next/crypto/jitterentropy.c`
- Purpose: standalone, no-optimization CPU-jitter entropy collector core used by the kernel wrapper. It implements timing-delta collection, memory-access noise, SHA3-based conditioning, and SP800-90B-style health tests.
- Important symbols: `struct rand_data` carries entropy pool state, noise-source config, APT/RCT counters, and failure flags; `jent_apt_*()` and `jent_rct_insert()` implement adaptive proportion and repetition-count tests; `jent_measure_jitter()` is the per-sample core; `jent_gen_entropy()` gathers enough non-stuck deltas to fill the conditioned pool; `jent_read_entropy()` exposes bytes and translates intermittent/permanent failures to `-2/-3`.
- Dependencies/integration: uses external hooks declared in `jitterentropy.h` for timing, allocation, SHA3 conditioning, and optional sample export. It reads `fips_enabled` to decide whether health tests are enforced.
- Risks/study notes: the `#error` on `__OPTIMIZE__` is ABI/build-critical; this file must be compiled without optimization. The health-test logic is dense and policy-sensitive; if studying correctness, focus on `jent_stuck()`, `jent_health_failure()`, and the startup validation in `jent_entropy_init()`.

## `sources/bpf-next/crypto/jitterentropy.h`
- Purpose: shared interface between the standalone jitterentropy core, kernel wrapper, and optional test interface.
- Important symbols: declares allocation/time/hash hooks, `jent_entropy_init()`, `jent_read_entropy()`, collector alloc/free, and conditional test-interface exports guarded by `CONFIG_CRYPTO_JITTERENTROPY_TESTINTERFACE`.
- Dependencies/integration: this header is the contract tying `jitterentropy.c`, `jitterentropy-kcapi.c`, and `jitterentropy-testing.c` together.
- Risks/study notes: the conditional inline stubs for test support mean the core can always call test hooks without extra `#ifdef` clutter.

## `sources/bpf-next/crypto/kdf_sp800108.c`
- Purpose: implements SP800-108 counter-mode KDF over a keyed shash/MAC and runs a self-test on module load when `CONFIG_CRYPTO_SELFTESTS` is enabled.
- Important symbols: `crypto_kdf108_ctr_generate()` iterates `counter || info...` into the MAC, concatenating digest blocks until `dlen` is satisfied; `crypto_kdf108_setkey()` rejects non-null IKM and enforces the spec condition `digestsize <= keylen`; the built-in test vector uses `"hmac(sha256)"`.
- Dependencies/integration: depends on shash API, `crypto/internal/kdf_selftest.h`, and `fips_enabled` for panic-on-selftest-failure behavior.
- Risks/study notes: truncation is handled via a stack `tmpbuffer` for the last partial block; on any error the destination buffer is zeroized. This file is narrow and good for studying the kernel’s KDF/selftest pattern.

## `sources/bpf-next/crypto/khazad.c`
- Purpose: registers the `khazad` 64-bit block cipher with fixed 16-byte keys and 8 rounds.
- Important symbols: `struct khazad_ctx` stores expanded encrypt/decrypt round keys; `khazad_setkey()` builds `E[]` using large precomputed T-tables and round constants `c[]`, then derives `D[]`; `khazad_crypt()` performs the round function with table lookups and a masked final round.
- Dependencies/integration: uses basic cipher API registration, unaligned big-endian loads/stores, and large static lookup tables `T0`..`T7`.
- Risks/study notes: this is classic table-driven block-cipher code, so the key schedule and final-round masking are the critical study areas. Like `fcrypt.c`, `key_len` is not locally validated; enforcement relies on crypto API metadata.

## `sources/bpf-next/crypto/kpp.c`
- Purpose: provides the frontend type implementation for Key-agreement Protocol Primitives. It lets the crypto core allocate/register KPP algorithms and instances.
- Important symbols: `crypto_kpp_type` supplies the `crypto_type` vtable for KPP TFMs; `crypto_kpp_init_tfm()`/`crypto_kpp_exit_tfm()` call optional algorithm-specific init/exit hooks; exported helpers include `crypto_alloc_kpp()`, `crypto_grab_kpp()`, `crypto_has_kpp()`, `crypto_register_kpp()`, and `kpp_register_instance()`.
- Dependencies/integration: depends on `crypto/internal/kpp.h`, netlink reporting, procfs display hooks, and local `internal.h`. It mirrors the same frontend pattern used elsewhere in the crypto subsystem.
- Risks/study notes: there is little protocol logic here; it is subsystem infrastructure. Study it alongside `struct crypto_type` in `internal.h` to understand how new KPP algorithms plug into generic allocation and user reporting.

## `sources/bpf-next/crypto/krb5/Kconfig`
- Purpose: Kconfig entry for the Kerberos 5 crypto library and its optional selftests.
- Important symbols/configuration: `CRYPTO_KRB5` is tristate and selects a large dependency set including `CRYPTO_KRB5ENC`, `AUTHENC`, `HMAC`, `CMAC`, AES/Camellia, CBC/CTS, and SHA1/SHA256/SHA512; `CRYPTO_KRB5_SELFTESTS` is a bool gated on `CRYPTO_KRB5`.
- Dependencies/integration: expresses that this library is a composition layer over existing skcipher/hash/authenc primitives rather than a standalone crypto stack.
- Risks/study notes: the selected algorithms reveal the supported Kerberos enctype families visible in the source files: AES-SHA1, AES-SHA2, and Camellia-CMAC.

## `sources/bpf-next/crypto/krb5/Makefile`
- Purpose: builds the Kerberos 5 crypto library objects into `krb5.o`.
- Important symbols/configuration: always includes `krb5_kdf.o`, `krb5_api.o`, `rfc3961_simplified.o`, `rfc3962_aes.o`, `rfc6803_camellia.o`, and `rfc8009_aes2.o`; conditionally includes `selftest.o` and `selftest_data.o` under `CONFIG_CRYPTO_KRB5_SELFTESTS`.
- Dependencies/integration: confirms file-level module composition and that selftests are separate translation units.
- Risks/study notes: this file is useful for scoping the subsystem boundary: everything listed here is part of one crypto library module rather than separate algorithm modules.

## `sources/bpf-next/crypto/krb5/internal.h`
- Purpose: internal contract for the Kerberos 5 crypto library. It defines the per-enctype/profile interface, convenience sizing macros, selftest data structures, and cross-file prototypes.
- Important symbols: `struct krb5_crypto_profile` is the core vtable covering PRF/KDF functions, AEAD/shash key derivation/loading, encrypt/decrypt, and MIC operations; macros like `krb5_aead_size()`, `krb5_shash_size()`, and `round16()` encode request/digest alignment rules; it declares the supported enctype descriptors and helpers implemented across the RFC-specific files.
- Dependencies/integration: depends on public `<crypto/krb5.h>`, hash/skcipher APIs, and scatterlists. The whole Kerberos implementation is organized around this header.
- Risks/study notes: this is the architectural map for the `krb5/` subtree. Reading the profile interface first makes the RFC-specific files much easier to follow.

## `sources/bpf-next/crypto/krb5/krb5_api.c`
- Purpose: public-facing Kerberos 5 crypto library API and module entry point. It exposes enctype lookup, buffer sizing helpers, and prepared/derived encryption/checksum handles plus encrypt/decrypt/MIC operations.
- Important symbols: `krb5_supported_enctypes[]` enumerates the six supported enctype descriptors; `crypto_krb5_find_enctype()`, `crypto_krb5_how_much_buffer()`, `crypto_krb5_how_much_data()`, and `crypto_krb5_where_is_the_data()` are helper APIs; `crypto_krb5_prepare_encryption()` and `crypto_krb5_prepare_checksum()` derive or load keys and allocate the underlying crypto handles.
- Dependencies/integration: delegates almost all cryptographic behavior through `krb5->profile` methods and the public kernel crypto alloc/setkey APIs. Module init only runs `krb5_selftest()`.
- Risks/study notes: this file is an API façade. The guard checks mostly validate buffer boundaries and transform allocation; actual enctype semantics live in the profile callbacks and enctype descriptor tables.

## `sources/bpf-next/crypto/krb5/krb5_kdf.c`
- Purpose: generic Kerberos key-derivation helpers shared across enctype families.
- Important symbols: `crypto_krb5_calc_PRFplus()` implements RFC 4402 `PRF+` by concatenating successive `PRF(K, n || S)` blocks; `krb5_derive_Kc()`, `krb5_derive_Ke()`, and `krb5_derive_Ki()` build 5-byte usage constants consisting of big-endian usage plus a seed byte (`KEY_USAGE_SEED_*`) and delegate to profile-specific `calc_K*`.
- Dependencies/integration: depends on the profile vtable in `internal.h` and allocation helpers like `round16()`. It is the shared layer between the public API and RFC-specific derivation functions.
- Risks/study notes: the key point is separation of generic usage-constant formation from enctype-specific PRF/KDF mechanics. The stack buffer for usage constants is aligned to `CRYPTO_MINALIGN`, which matters for some crypto backends.

## `sources/bpf-next/crypto/krb5/rfc3961_simplified.c`
- Purpose: implements the RFC 3961 “simplified profile” used by AES-SHA1 style Kerberos enctypes and reused for generic MIC/AEAD packaging. It covers n-fold, DK/PRF derivation, authenc key packaging, AEAD encrypt/decrypt, and MIC generation/verification.
- Important symbols: `crypto_shash_update_sg()` hashes scatterlists; `rfc3961_nfold()` and `rfc3961_calc_DK()` implement the RFC’s string-to-key derivation mechanics over repeated block-cipher encryption; `authenc_derive_encrypt_keys()` packages `Ki || Ke` behind `CRYPTO_AUTHENC_KEYA_PARAM`; `krb5_aead_encrypt()`/`decrypt()` and `rfc3961_get_mic()`/`verify_mic()` provide common buffer-format handlers.
- Dependencies/integration: depends on authenc AEADs, sync skcipher APIs, hash APIs, random bytes, scatterlists, and the Kerberos profile contract. RFC 3962 and parts of RFC 6803/RFC 8009 reuse these helpers.
- Risks/study notes: padding currently computes to zero in the visible code path, so supported enctypes appear to rely on ciphertext-stealing/block mode behavior rather than explicit padding here. The MIC verifier uses plain `memcmp()` rather than a constant-time compare, which is worth scrutinizing if this path is security-sensitive.

## `sources/bpf-next/crypto/krb5/rfc3962_aes.c`
- Purpose: declares the AES128/AES256 CTS-HMAC-SHA1 Kerberos enctype descriptors.
- Important symbols: `krb5_aes128_cts_hmac_sha1_96` and `krb5_aes256_cts_hmac_sha1_96` define enctype IDs, checksum type IDs, algorithm names (`krb5enc(hmac(sha1),cts(cbc(aes)))`, `hmac(sha1)`), key/checksum lengths, and bind both to `rfc3961_simplified_profile`.
- Dependencies/integration: pure data tables consumed by `krb5_api.c` and profile helpers. They select AES CTS-CBC for derivation/encryption and HMAC-SHA1 for checksumming.
- Risks/study notes: no executable logic here; the main value is parameterization. Note that checksum length is 12 bytes while key material lengths track AES key size.

## `sources/bpf-next/crypto/krb5/rfc6803_camellia.c`
- Purpose: implements the RFC 6803 Camellia Kerberos profile, especially the `KDF-FEEDBACK-CMAC` derivation and PRF, then declares Camellia enctype descriptors.
- Important symbols: `rfc6803_calc_KDF_FEEDBACK_CMAC()` repeatedly computes `CMAC(key, K(i-1) | i | constant | 0x00 | k)` until enough bytes are produced; `rfc6803_calc_PRF()` derives `Kp` from `"prf"` and then CMACs the input string; `rfc6803_crypto_profile` reuses RFC 3961 AEAD/MIC helpers but swaps in the CMAC-based derivation functions.
- Dependencies/integration: depends on keyed shash CMAC, the shared authenc/checksum packaging helpers, and the Kerberos profile contract.
- Risks/study notes: this file mixes new derivation logic with reused transport/MIC framing. The most important thing to study is how the CMAC-based KDF replaces the RFC 3961 DK path while leaving the outer buffer format unchanged.

## `sources/bpf-next/crypto/krb5/rfc8009_aes2.c`
- Purpose: implements RFC 8009 AES with HMAC-SHA2 Kerberos profile, including HMAC-SHA2 KDF/PRF and slightly different AEAD associated-data handling.
- Important symbols: `rfc8009_calc_KDF_HMAC_SHA2()` computes `HMAC(key, 0x00000001 | label | 0x00 | context | k)` and truncates; `rfc8009_calc_Ke()` and `rfc8009_calc_Ki()` specialize output lengths for encryption and checksum keys; `rfc8009_encrypt()`/`decrypt()` differ from RFC 3961 by prepending the starting IV as associated data to the AEAD request; the enctype descriptors bind AES128/SHA256 and AES256/SHA384 parameter sets.
- Dependencies/integration: depends on authenc AEADs, HMAC-SHA256/SHA384 shash transforms, and shared helpers from `rfc3961_simplified.c`.
- Risks/study notes: the AEAD wrapper behavior is the key difference from older Kerberos profiles, not just the hash algorithm. Also note the descriptor fields: `cksum_len` is 16 or 24 bytes, while `prf_len` expands to 32 or 48 bytes for SHA-256/SHA-384.
