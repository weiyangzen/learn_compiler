## `sources/bpf-next/include/crypto/if_alg.h`
AF_ALG userspace socket interface internals: `alg_sock`, `af_alg_ctx`, `af_alg_async_req`, and `af_alg_type` define per-socket state, async request layout, and algorithm backends for AEAD/skcipher. It depends on net sockets, scatterlists, and crypto request types; integration is the bridge between `AF_ALG` syscalls and kernel crypto implementations. Main risks are refcount/lifetime mistakes, send/recv buffer accounting via `used`/`rcvused`, SG pinning, and IV/AAD state carried across partial operations; study with focus on `accept*`, `sendmsg`, poll, and SG helpers.

## `sources/bpf-next/include/crypto/internal/acompress.h`
Internal async compression API for algorithm authors: `acomp_alg`, per-CPU stream support, `acomp_walk`, registration helpers, and fallback/on-stack request helpers (`ACOMP_FBREQ_ON_STACK`). It builds on `crypto/acompress.h`, `algapi`, scatterwalk, workqueues, and per-CPU state. Risks center on request flag interpretation (virt vs SG, DMA vs non-DMA), stream locking, and correct fallback cloning of request metadata.

## `sources/bpf-next/include/crypto/internal/aead.h`
Internal AEAD template/instance header exposing `aead_instance`, `crypto_aead_spawn`, request/context accessors, queue helpers, and register/unregister entry points. It layers on public AEAD plus `algapi`; integration role is enabling templates/wrappers to grab child AEADs and size request/DMA context correctly. Study `aead_request_ctx_dma()`, `crypto_aead_set_reqsize*_dma()`, and instance/spawn conversions because alignment and instance layout are ABI-sensitive.

## `sources/bpf-next/include/crypto/internal/akcipher.h`
Internal asymmetric cipher helper header for template instances and spawns around `akcipher_alg`. Important symbols are `akcipher_instance`, `crypto_akcipher_spawn`, request/tfm ctx DMA helpers, reqsize setters, and registration/grab functions. Risks are the usual instance-layout/container-of assumptions plus key-dependent `max_size`/reqsize usage; compare it with public `crypto/akcipher.h` when tracing RSA-style wrappers.

## `sources/bpf-next/include/crypto/internal/cipher.h`
Internal single-block cipher wrapper API (`crypto_cipher`) over generic `crypto_tfm`, used mainly by templates and simple block-mode implementations. Key pieces are allocation/free helpers, `crypto_cipher_setkey/encrypt_one/decrypt_one`, and spawn helpers for child ciphers. Integration role is providing block-primitive access beneath higher-level skcipher templates; risks are block-size/alignment assumptions and using this only for `CRYPTO_ALG_TYPE_CIPHER`, not stream/mode stateful transforms.

## `sources/bpf-next/include/crypto/internal/des.h`
DES/3DES key validation helpers, especially weak-key and FIPS-mode enforcement. `crypto_des_verify_key()` checks single DES via `des_expand_key()`, while `des3_ede_verify_key()` rejects degenerate 3DES key relationships and clears temporary key material. Integration role is shared policy enforcement for skcipher/AEAD setkey paths; study the distinction between `-ENOKEY` and `-EINVAL` and the stricter FIPS behavior.

## `sources/bpf-next/include/crypto/internal/drbg.h`
Tiny DRBG helper header for SP800-90A derivation code: `drbg_cpu_to_be32()` and linked-list concatenation via `drbg_string`. Dependencies are endian helpers and kernel lists. Risk is mostly format correctness: the code assumes 32-bit big-endian serialization and concatenation order matters for derivation inputs.

## `sources/bpf-next/include/crypto/internal/ecc.h`
Core ECC internal ABI: curve digit constants, raw ECDSA signature layout, endian conversion helpers, public-key/private-key validation, key generation, ECDH shared secret, point allocation, and low-level VLI arithmetic hooks. It depends on `ecc_curve.h` and unaligned access, and integrates underneath ECDH/ECDSA templates (`ecdsa_x962_tmpl`, `ecdsa_p1363_tmpl`). Risks are high: unusual limb format/endian rules, curve-specific digit counts, and constant-time arithmetic expectations; study the documented raw signature and `ecc_swap_digits()` conventions first.

## `sources/bpf-next/include/crypto/internal/engine.h`
Internal definition of `crypto_engine`, the queued hardware-request pump for crypto accelerators. It ties together a guarded `crypto_queue`, `kthread_worker`, current request tracking, retry semantics, and a device pointer. Integration role is common engine plumbing for hardware drivers; risks are queue locking, backlog ordering, and worker lifetime.

## `sources/bpf-next/include/crypto/internal/geniv.h`
Minimal internal AEAD geniv wrapper interface exposing `aead_geniv_ctx` plus alloc/init/exit helpers. It depends on internal AEAD instance machinery and carries child transform plus aligned salt. Study this as template glue for generated-IV AEAD modes; risks are mostly correct child ownership and salt sizing/alignment.

## `sources/bpf-next/include/crypto/internal/hash.h`
Main internal hash framework header for ahash/shash/template authors. It defines feature flags, `ahash_instance`/`shash_instance`, spawn types, hash walking, request/state export-core helpers, fallback-on-stack support, and many ctx/reqsize accessors. Integration is broad across async/sync hash wrappers; risks include subtle flag semantics, DMA alignment, block-only coresize handling, and correct cloning/zeroization of fallback requests.

## `sources/bpf-next/include/crypto/internal/kdf_selftest.h`
Self-test helper for KDF implementations using a shash backend. `kdf_testvec` describes test inputs, and `kdf_test()` allocates a `crypto_shash`, calls provided setkey/generate callbacks, compares output, and logs failures. Risk/study point: allocation failure is collapsed to `-ENOMEM` even for `crypto_alloc_shash()` errors, so this is a simple harness rather than a rich diagnostics layer.

## `sources/bpf-next/include/crypto/internal/kpp.h`
Internal KPP template/spawn support around public `crypto_kpp`: `kpp_instance`, `crypto_kpp_spawn`, DMA-aware ctx helpers, registration, and spawn lifecycle functions. It integrates template-created key agreement algorithms with the generic crypto core. Risks are instance-layout assumptions and key-size/request-size dependent callers; compare with the public `include/crypto/kpp.h` for full request semantics.

## `sources/bpf-next/include/crypto/internal/poly1305.h`
Internal low-level Poly1305 block/core API, separating whole-block arithmetic from higher-level buffering. Key entry points are `poly1305_core_setkey`, `poly1305_core_blocks`, `poly1305_core_emit`, plus generic block helpers that initialize/update/finalize `poly1305_block_state`. Risks are caller obligations: only whole blocks, correct `hibit`/padding behavior, and optional nonce semantics.

## `sources/bpf-next/include/crypto/internal/rng.h`
Internal RNG registration/context helper header for `rng_alg`. It exposes register/unregister helpers, optional `crypto_del_default_rng()` based on config, and a direct `crypto_rng_set_entropy()` wrapper. Integration role is algorithm registration and internal entropy plumbing; study config-gated stubs because behavior differs when RNG support is not built.

## `sources/bpf-next/include/crypto/internal/rsa.h`
RSA helper interface for parsing BER/DER public/private keys into `rsa_key`, setting child `akcipher` keys, and exporting PKCS#1-related templates. Important symbols are the raw component pointers/sizes in `rsa_key` and `rsa_set_key()`, which also bounds `crypto_akcipher_maxsize()` to `PAGE_SIZE`. Risks are encoded-key parsing correctness and modulus-size assumptions used by padding wrappers.

## `sources/bpf-next/include/crypto/internal/scompress.h`
Internal synchronous compression counterpart to `acompress`. `scomp_alg` adds direct `compress/decompress` callbacks with a shared `crypto_acomp_streams` facility, and helpers expose tfm/algorithm access plus bulk registration. Integration role is offering a sync front-end for compressors that may also support async wrappers; main risks are per-CPU stream context handling and buffer length update contracts.

## `sources/bpf-next/include/crypto/internal/sig.h`
Internal public-key signature template header. It defines `sig_instance`, `crypto_sig_spawn`, registration/grab/drop helpers, and instance context accessors for the public `sig_alg` API. Risks are standard template-instance ABI/layout issues; study this together with `include/crypto/sig.h` to see where templates sit relative to direct sign/verify consumers.

## `sources/bpf-next/include/crypto/internal/simd.h`
Shared SIMD-usage helpers for crypto code. It exposes registration wrappers for SIMD-compatible AEADs and defines `crypto_simd_usable()`, which conditionally disables SIMD during full self-tests via a per-CPU flag. Integration role is gating vectorized fast paths safely; the key study point is that self-tests can intentionally force scalar fallbacks.

## `sources/bpf-next/include/crypto/internal/skcipher.h`
Internal skcipher/lskcipher framework for template authors and walkers. It defines instance/spawn types, `skcipher_walk`, reqsize/DMA helpers, registration APIs, simple-mode helpers (`skcipher_ctx_simple`), and public-child grabbing for both classic and linear skcipher forms. Risks are numerous: walk semantics, block/chunk/state sizing, alignment, simple-template child ownership, and distinguishing `skcipher` from `lskcipher` continuations.

## `sources/bpf-next/include/crypto/kdf_sp800108.h`
Public API for SP800-108 counter-mode KDF generation and setkey. `crypto_kdf108_ctr_generate()` uses a keyed or unkeyed shash with caller-supplied info vectors; `crypto_kdf108_setkey()` enforces the SP800-108 seed-key constraints and explicitly rejects IKM input. Study note: callers must pack `Label || 0x00 || Context` themselves.

## `sources/bpf-next/include/crypto/kpp.h`
Public KPP API defining `kpp_request`, `crypto_kpp`, `kpp_alg`, allocation/free helpers, request setup, packed `kpp_secret`, and operations for set-secret, public-key generation, and shared-secret computation. It depends on generic async crypto and scatterlists; integration role is the consumer-facing Diffie-Hellman/ECDH-style API. Risks are output buffer sizing (`dst_len` is in/out), key-packet format being algorithm-specific, and async callback/lifetime handling.

## `sources/bpf-next/include/crypto/krb5.h`
Kernel-facing Kerberos v5 crypto API and type tables. It defines wire-format enctype/cksum constants, `krb5_enctype`, buffer sizing helpers, AEAD/shash preparation, MIC/encrypt/decrypt entry points, and PRF+/KDF support. Integration role is mapping Kerberos protocol identifiers to kernel crypto primitives; risks are protocol ABI correctness, buffer offset calculations, and tight coupling to enctype-specific profile callbacks.

## `sources/bpf-next/include/crypto/md5.h`
Public MD5/HMAC-MD5 constants and incremental/one-shot interfaces. Key data structures are `md5_ctx`, `hmac_md5_key`, and `hmac_md5_ctx`; the file also exposes zero-message hash and prepared-key APIs. Risks are mostly security-policy oriented: MD5 is legacy, but this header still matters for compatibility, so study zeroization guarantees and prepared-key reuse patterns.

## `sources/bpf-next/include/crypto/mldsa.h`
Public verifier-only API for ML-DSA post-quantum signatures. It defines parameter-set enum values, fixed public-key/signature sizes, `mldsa_verify()`, and a unit-test-only helper behind `CONFIG_CRYPTO_LIB_MLDSA_KUNIT_TEST`. Integration role is a narrow verification library; risks are malformed-length handling (`-EBADMSG`) and config-dependent test surface.

## `sources/bpf-next/include/crypto/nh.h`
Public NH hash primitive constants and one-shot API used by Adiantum. It documents the parameterization (little-endian, 32-bit words, 4 passes, 1024-byte max message segment) and exposes `nh()`. Study note: this hashes only one 1024-byte segment, so higher-level callers must segment longer messages themselves.

## `sources/bpf-next/include/crypto/null.h`
Pure constant header for NULL cipher/hash parameters (`KEY/BLOCK/DIGEST/IV` sizes). Integration role is enabling generic code to reason about no-op algorithms without special-casing sizes. No real logic risk, but it is ABI-defining for null algorithm registrations.

## `sources/bpf-next/include/crypto/padlock.h`
VIA PadLock driver constants: alignment, log prefix, algorithm priorities, and stack alignment selection by `CONFIG_64BIT`. Integration role is shared configuration for the driver’s assembly/C glue. Risks are low but hardware-facing: alignment and priority values directly shape registration/stack assumptions.

## `sources/bpf-next/include/crypto/pcrypt.h`
Parallel crypto request wrapper around `padata`. `pcrypt_request` embeds `padata_priv` plus caller context, and helpers convert between `pcrypt_request` and `padata_priv`. Integration role is scheduling crypto work in parallel while preserving request-local context; study lifetime rules around embedded async state.

## `sources/bpf-next/include/crypto/pkcs7.h`
Public PKCS#7 parser/verification API exposing parse/free, content extraction, trust validation, detached-data supply, verification, and digest extraction. It depends on key verification and public-key support. Risks are parser/verification pipeline coupling and detached-content workflows; this is interface-only, so follow the parser/trust/verify split in implementation files.

## `sources/bpf-next/include/crypto/poly1305.h`
Public Poly1305 state/layout header with constants, opaque-ish key/state unions, block-state, descriptor context, and init/update/final APIs. It integrates as the higher-level buffered MAC API over the lower-level internal core header. Risks are implementation-defined limb storage and the config-sized `opaque_r` union, which matters for consumers embedding these structs.

## `sources/bpf-next/include/crypto/public_key.h`
Kernel asymmetric public-key object model. `public_key` stores key material plus OIDs/flags, `public_key_signature` stores verifier inputs, and the header exposes free helpers, keyring restriction hooks, query/verify APIs, and config-gated verification stubs. Integration role is common trust/signature infrastructure; risks are policy-sensitive restriction helpers and config-dependent no-op fallbacks.

## `sources/bpf-next/include/crypto/rng.h`
Public RNG API defining `rng_alg`, `crypto_rng`, `crypto_stdrng_get_bytes()`, allocation/free, generate/reset/seedsize helpers, and FIPS-sensitive standard RNG selection. Integration role is the consumer and algorithm contract for RNGs. Main study points are `fips_enabled` behavior, the distinction between seeded RNGs and the special `krng`, and sleepability requirements.

## `sources/bpf-next/include/crypto/scatterwalk.h`
Core SG walking/mapping helper header used across crypto code. It provides start/skip/next/done helpers, HIGHMEM-aware mapping logic, D-cache flushing for destinations, SG slicing/chaining, and memcpy helpers for SG lists. Risks are subtle and performance-critical: page-boundary clamping differs with HIGHMEM, callers must use `done_src/dst` correctly, and SG chaining can hide multi-entry originals behind two descriptors.

## `sources/bpf-next/include/crypto/serpent.h`
Public Serpent cipher constants, expanded-key context, and key/block primitive prototypes. Integration role is shared common definitions for Serpent implementations. Study note: `SERPENT_MIN_KEY_SIZE` is `0`, so actual key validation behavior lives in `serpent_setkey()` rather than the constants alone.

## `sources/bpf-next/include/crypto/sha1.h`
Public SHA-1/HMAC-SHA1 constants, state structs, incremental and one-shot digest APIs, plus prepared HMAC key support. Integration role is compatibility hashing and helper reuse. Risks mirror MD5: legacy algorithm status, but careful zeroization and prepared-key reuse are explicitly documented.

## `sources/bpf-next/include/crypto/sha2.h`
Large public SHA-224/256/384/512 and HMAC API header with constants, initial vectors, state structs, shared internal context types (`__sha256_ctx`, `__sha512_ctx`), prepared-key abstractions, and one-shot/incremental entry points. Integration role is both generic consumer API and shared ABI for optimized implementations. Study the typed wrappers over shared internals, plus special APIs like `sha256_finup_2x()` and the zero-message hash exports.

## `sources/bpf-next/include/crypto/sha3.h`
Public SHA-3/SHAKE API with fixed digest sizes, rate/block constants, `sha3_state`, shared `__sha3_ctx`, incremental and one-shot digest/XOF operations, and explicit zeroization helpers. Integration role is common Keccak-family API. Risks are mode misuse: digest contexts and SHAKE contexts share machinery but squeezing cannot be followed by more absorb operations.

## `sources/bpf-next/include/crypto/sig.h`
Public signature API over `crypto_sig`/`sig_alg`, including allocation/free, keysize/digestsize/maxsize introspection, sign/verify, and public/private key setters. Integration role is a generic signature interface distinct from `akcipher`; risks are optional callbacks (`sign`, `verify`, `set_priv_key`, `digest_size`, `max_size`) and caller assumptions about keys already being loaded.

## `sources/bpf-next/include/crypto/skcipher.h`
Primary public symmetric-key cipher API for async `skcipher`, sync wrapper `crypto_sync_skcipher`, and linear `lskcipher`. It defines request layout, algorithm contracts (`skcipher_alg`, `lskcipher_alg`, common block/chunk/state properties), allocation/free, setkey, encrypt/decrypt/export/import, request allocation/callback/data setup, and many property accessors. This is a central crypto ABI; risks are request lifetime/zeroization, correct IV/state sizing, distinguishing async scatterlist vs linear interfaces, and respecting chunk/block semantics.

## `sources/bpf-next/include/crypto/sm3.h`
Public SM3 hash constants, IV words, state struct, and incremental/one-shot API. Integration role is the standard kernel-facing SM3 interface. Study is straightforward: the API mirrors SHA-family headers, with explicit final-time zeroization.

## `sources/bpf-next/include/crypto/sm4.h`
Public SM4 block-cipher constants, key schedule context, round constants/S-box exports, and key expansion/block encrypt-decrypt prototypes. Integration role is common definitions for SM4 implementations and wrappers. Risks are low at interface level; key schedule generation is the validation choke point since only invalid key size/pointer should fail.

## `sources/bpf-next/include/crypto/streebog.h`
Minimal public state definition header for Streebog-256/512: digest/block sizes plus 512-bit state words and aggregate `streebog_state`. Integration role is shared structure definition rather than a full API surface. Study note: no functions are exposed here, so consumers are expected to use implementation-specific wrappers elsewhere.

## `sources/bpf-next/include/crypto/twofish.h`
Public Twofish constants and expanded-key context layout, plus setkey prototypes. Integration role is common key schedule/state definition for Twofish users. Risk/study point: the context embeds large precomputed S-box/MDS tables, so stack/embedding size matters.

## `sources/bpf-next/include/crypto/utils.h`
Generic crypto utility helpers for XOR and constant-time memory comparison. `crypto_xor()` / `crypto_xor_cpy()` have fast unaligned constant-size paths guarded by `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`; `crypto_memneq()` wraps a noinline constant-time core. Integration role is cross-algorithm helper reuse; risks are mainly around assuming constant-time behavior only for equality testing, not ordering.

## `sources/bpf-next/include/crypto/xts.h`
XTS-mode key verification helper for skciphers. `xts_verify_key()` enforces even split key sizes, stricter FIPS combined lengths (32 or 64 bytes), and non-identical data/tweak keys when FIPS or weak-key forbiddance is active, using `crypto_memneq()`. Study this when reading XTS mode setkey paths because policy enforcement is centralized here.

## `sources/bpf-next/include/cxl/cxl.h`
Core CXL internal type definitions: device type enum, parsed register block groups (`cxl_regs`), register maps, DPA performance/partition descriptors, and `cxl_dev_state` with mailbox/features embedding. It depends on node/ioport resources and mailbox/features headers; integration role is the base state object for CXL mem/type-2 drivers. Risks are packed register-map assumptions, embedded-state allocation via `devm_cxl_dev_state_create()`, and config-gated `cxlfs`.

## `sources/bpf-next/include/cxl/einj.h`
CXL error-injection interface with config-gated real functions or `-ENXIO` stubs. Exposed operations are showing available error types, injecting endpoint/RCH errors, and checking initialization. Study note: callers must handle the feature being compiled out cleanly.

## `sources/bpf-next/include/cxl/event.h`
Large CXL event/CPER ABI header defining packed event record formats, media/DRAM/memory-module/sparing records, health info, CPER protocol error structures, RAS capability register snapshots, and workqueue handoff helpers. Integration role is translating firmware/hardware event logs into kernel work items. Risks are high ABI sensitivity: packed layouts must match CXL/UEFI specs exactly, validity-bit semantics differ by record type, and multiple feature blocks are config-gated.

## `sources/bpf-next/include/cxl/features.h`
CXL feature-discovery/control surface: kernel-known feature UUID constants, feature capability enum, and `cxl_features_state` holding discovered `cxl_feat_entry` arrays. Integration role is binding mailbox-managed device features to fwctl/userspace exposure. Risks are config dependence (`CONFIG_CXL_FEATURES`) and the counted flexible array allocation contract.

## `sources/bpf-next/include/cxl/mailbox.h`
CXL mailbox command ABI: `cxl_mbox_cmd` models one hardware command submission, while `cxl_mailbox` tracks enabled/exclusive commands, payload sizing, locking/waiting, device transport callback, and feature capability. Integration role is the command transport beneath CXL mem/features management. Study `size_out` as both input cap and output actual size, plus the mutex/rcuwait synchronization contract.

## `sources/bpf-next/include/drm/Makefile`
Header self-test build rule for DRM includes. It discovers all `*.h`, generates `*.hdrtest` targets under `CONFIG_DRM_HEADER_TEST`, compiles each header twice to catch missing guards, runs kernel-doc, then touches the output. Integration role is build-time hygiene; risk is mostly tooling-related if headers are not self-contained or kernel-doc clean.

## `sources/bpf-next/include/drm/amd/isp.h`
Small AMD ISP interface exposing platform data (`adev`, `asic_type`, MMIO size) and DMA-buffer/kernel-buffer allocation/free helpers. Integration role is a thin driver-facing abstraction for buffer management around an ISP block. Risks are opaque buffer-object ownership and device-specific address-space assumptions that are not documented here.

## `sources/bpf-next/include/drm/amd_asic_type.h`
AMD GPU ASIC enumeration header with stable `enum amd_asic_type`, exported name table, and device/revision quirk mapping struct. Integration role is common cross-driver identification and quirk dispatch. Study note: numeric ordering is part of the implicit ABI for in-tree users, so insertions are likely sensitive.

## `sources/bpf-next/include/drm/bridge/analogix_dp.h`
Platform interface for the Analogix DP core. It defines supported SoC types, a helper `is_rockchip()`, `analogix_dp_plat_data` with panel/encoder/connector hooks and power/attach/mode callbacks, plus probe/bind/suspend/CRC/AUX accessors. Risks are platform callback completeness and connector ownership, especially when `skip_connector` is set.

## `sources/bpf-next/include/drm/bridge/aux-bridge.h`
Auxiliary bridge registration helpers for DRM DP HPD/AUX bridging, with config-gated real APIs or benign stubs. Important functions are `drm_aux_bridge_register()`, DP HPD bridge allocation/add/register, and HPD status notification. Integration role is optional bridge-device plumbing; risks are feature-detection and callers accidentally treating stub success as a fully functional bridge.

## `sources/bpf-next/include/drm/bridge/dw_dp.h`
Minimal platform contract for a Synopsys DesignWare DP bridge. It defines pixel-mode constants, `dw_dp_plat_data` (`max_link_rate`, `pixel_mode`), and `dw_dp_bind()`. Study note: the API surface is intentionally narrow, so actual policy and resource lifetime live in the implementation side not shown here.
