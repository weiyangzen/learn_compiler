## `sources/bpf-next/crypto/Kconfig`
Defines the kernel crypto subsystem feature matrix. `menuconfig CRYPTO` gates the whole tree, then subdivides core helpers, public-key crypto, block ciphers, modes, AEADs, hashes/MACs, CRCs, compression, RNG, and AF_ALG userspace interfaces.

Important symbols are the type-enabling layers (`CRYPTO_ALGAPI*`, `CRYPTO_AEAD*`, `CRYPTO_SKCIPHER*`, `CRYPTO_HASH*`, `CRYPTO_AKCIPHER*`, `CRYPTO_KPP*`, `CRYPTO_ACOMP*`) and manager/self-test knobs (`CRYPTO_MANAGER*`, `CRYPTO_SELFTESTS`, `CRYPTO_FIPS`). Many leaf algorithms select framework pieces rather than depending on them directly, so enablement cascades through `select`.

Integration role: this file is the top-level contract between users, architecture-specific accelerators, generic implementations, and userspace interfaces. It also pulls in arch crypto Kconfigs, driver Kconfigs, asymmetric key support, certs, and Kerberos crypto.

Risks/study notes: `select` chains are dense, so small config changes can implicitly enable large parts of the stack. FIPS mode is tightly constrained by DRBG, self-tests, and module signature state. Obsolete algorithm exposure is intentionally fenced behind `CRYPTO_USER_API_ENABLE_OBSOLETE`, which matters for AF_ALG compatibility versus internal kernel use.

## `sources/bpf-next/crypto/Makefile`
Build manifest for the crypto core and generic algorithms. It maps Kconfig symbols to object composition, including framework types (`crypto_algapi.o`, `crypto_skcipher.o`, `crypto_hash.o`, `cryptomgr.o`) and concrete algorithms/templates.

Important build wiring includes generated ASN.1 object dependencies for RSA/ECDSA/ECRDSA, conditional BPF integration (`bpf_crypto_skcipher.o` only when `CONFIG_BPF_SYSCALL=y`), and arch-tuned AEGIS NEON flags. `CONTEXT_ANALYSIS := y` is a local make variable visible here but its consumer is not shown in this prompt.

Integration role: this is where the Kconfig surface becomes linkable code. It ties together generic implementations, template modules, async helpers, AF_ALG frontends, RNG pieces, and subdirectories like `async_tx/`, `asymmetric_keys/`, and `krb5/`.

Risks/study notes: several objects depend on exact compiler flags (`wp512`, `serpent`, `jitterentropy`, AEGIS NEON) for correctness or performance. The AEGIS ARM/ARM64 blocks are sensitive to toolchain and register allocation assumptions. Generated ASN.1 headers are hard dependencies for the public-key objects.

## `sources/bpf-next/crypto/acompress.c`
Implements the asynchronous compression (`acomp`) type and the adapter layer between virtual-buffer requests, scatterlist requests, synchronous fallback requests, and per-CPU stream contexts.

Key symbols: `crypto_acomp_type`, `crypto_acomp_init_tfm()`, `crypto_acomp_compress()/decompress()`, request chaining helpers (`acomp_save_req`, `acomp_reqchain_done`, `acomp_do_req_chain`), stream helpers (`crypto_acomp_alloc_streams`, `_crypto_acomp_lock_stream_bh`), and walk helpers (`acomp_walk_*`). The file also exposes registration APIs for `acomp_alg`.

Dependencies include `crypto/internal/acompress.h`, scatterwalk, workqueues, per-CPU storage, and `compress.h`. It integrates both native async acomp algorithms and shims for sync compression via fallback requests and SG wrapping of virt buffers.

Risks/study notes: on-stack requests are explicitly rejected for async transforms (`-EAGAIN`). Request mutation during virt/SG conversion means completion-path restoration is critical. The per-CPU stream allocator lazily fills contexts via workqueue, so callers can temporarily fall back to the first possible CPU’s stream.

## `sources/bpf-next/crypto/adiantum.c`
Implements the Adiantum length-preserving encryption template as an `skcipher` instance over a stream cipher plus a 128-bit block cipher. The visible implementation follows the paper’s two-hash-plus-middle-blockcipher structure.

Important symbols: `adiantum_setkey()`, `adiantum_hash_header()`, `adiantum_hash_message()`, `adiantum_crypt()`, `adiantum_supported_algorithms()`, and `adiantum_create()`. The TFM context stores spawned inner transforms plus derived Poly1305/NH subkeys.

Dependencies include XChaCha, Poly1305 core, NH, scatterwalk, and template/spawn APIs. The template only accepts `xchacha12` or `xchacha20` as stream ciphers and block ciphers with 128-bit blocks and usable 256-bit keys.

Integration role: this is a template algorithm registered as `adiantum(streamcipher,blockcipher)`, not a standalone primitive. It relies on the generic template instantiation path in the crypto manager/template layer.

Risks/study notes: correctness depends on exact treatment of the last 16-byte right-hand block and on the scatterlist fast/slow paths producing identical hashes. `req->cryptlen` must be at least 16. The optional third template parameter is now rejected, so old userspace naming conventions would fail.

## `sources/bpf-next/crypto/aead.c`
Core API support for AEAD transforms. It wraps algorithm callbacks with key-state handling, authsize validation, TFM initialization, algorithm registration, and type-specific allocation/spawn helpers.

Important symbols: `crypto_aead_setkey()`, `crypto_aead_setauthsize()`, `crypto_aead_encrypt()/decrypt()`, `crypto_aead_type`, `crypto_alloc_aead()`, `crypto_alloc_sync_aead()`, and `crypto_register_aead()`. `setkey_unaligned()` handles alignment-masked algorithms by copying keys into aligned temporary storage.

Dependencies include `crypto/internal/aead.h`, cryptouser reporting/proc display hooks, and generic alg registration utilities from `internal.h`. The file is the central frontend for all AEAD implementations and templates.

Risks/study notes: decrypt rejects requests shorter than the configured authsize. `crypto_alloc_sync_aead()` forbids async implementations and checks `MAX_SYNC_AEAD_REQSIZE`. AEAD algorithms with large `maxauthsize`, `ivsize`, or `chunksize` are rejected up front in `aead_prepare_alg()`.

## `sources/bpf-next/crypto/aegis-neon.h`
Small interface header declaring the NEON-accelerated AEGIS-128 routines: init, update, encrypt/decrypt chunk, and final/tag handling.

Its role is strictly ABI-like within this subset: it separates the generic/simd wrapper code from the ARM/ARM64 NEON inner implementation.

Study note: all functions are void-pointer based, so structure layout compatibility is assumed rather than type-checked here.

## `sources/bpf-next/crypto/aegis.h`
Common AEGIS definitions shared by generic and SIMD code. It defines `union aegis_block`, alignment helpers, the external SIMD capability functions, and a software AES round helper built on `aes_enc_tab`.

Important symbols: `AEGIS_BLOCK_SIZE`, `AEGIS_ALIGNED()`, `crypto_aegis_block_xor()`, `crypto_aegis_block_and()`, and `crypto_aegis_aesenc()`. `aegis128_have_aes_insn` is exported as a global capability flag.

Dependencies include `<crypto/aes.h>` for the AES tables and Linux bit/alignment helpers. The header is performance-sensitive: helpers are `__always_inline` and operate directly on little-endian word views.

Risks/study notes: `crypto_aegis_aesenc()` depends on the AES table implementation and endian conversions being exact. Alignment assumptions are explicit and used to choose faster block paths in the core implementation.

## `sources/bpf-next/crypto/aegis128-core.c`
Generic AEGIS-128 AEAD implementation plus optional SIMD-backed fast path selection. It provides the algorithm state machine, AD handling, chunk encryption/decryption, final tag generation, and algorithm registration.

Important symbols: `struct aegis_state`, `crypto_aegis128_init()`, `crypto_aegis128_process_ad()`, `crypto_aegis128_process_crypt()`, `crypto_aegis128_final()`, and the two registered `aead_alg` objects (`aegis128-generic`, `aegis128-simd`). `have_simd` is a static key used to cheaply gate SIMD dispatch.

Dependencies include AEAD core, scatterwalk, skcipher walk helpers, and the SIMD wrapper API declared in `aegis.h`. The implementation supports partial final blocks and wipes plaintext on authentication failure.

Risks/study notes: decrypt failure handling intentionally re-walks output and zeroes it, matching the security comment in the file. `setauthsize` only accepts 8..16 bytes. SIMD and generic paths must remain behaviorally identical, especially around partial blocks and tag verification.

## `sources/bpf-next/crypto/aegis128-neon-inner.c`
Low-level ARM/ARM64 NEON implementation of AEGIS-128 primitives. It contains AES-round code, state load/save, partial-block handling, and final tag comparison/emission.

Important symbols: `aegis_aes_round()`, `aegis128_update_neon()`, `preload_sbox()`, and exported entry points `crypto_aegis128_*_neon()`. The code has separate behavior for ARM64 with/without AES instructions and AArch32 helper shims for missing table intrinsics.

Dependencies are arch NEON intrinsics/inline asm, `crypto_aes_sbox`, and the declarations from `aegis-neon.h`. It is tightly coupled to the compiler flags configured in `crypto/Makefile`.

Risks/study notes: this file is highly toolchain- and architecture-sensitive. The partial-block logic uses permutation tables and in-place buffer tricks; it is compact but easy to regress. The ARM64 no-AES-instruction path manually emulates AES round pieces using table lookups and vector ops.

## `sources/bpf-next/crypto/aegis128-neon.c`
Thin SIMD wrapper layer around the NEON inner functions. It performs feature detection and ensures calls execute inside `scoped_ksimd()` regions.

Important symbols: `crypto_aegis128_have_simd()`, `crypto_aegis128_init_simd()`, `crypto_aegis128_update_simd()`, `crypto_aegis128_encrypt_chunk_simd()`, `crypto_aegis128_decrypt_chunk_simd()`, and `crypto_aegis128_final_simd()`.

Dependencies are ARM CPU feature helpers and `asm/simd.h`. Integration-wise, the generic AEGIS core calls these wrappers when the static key/capability path says SIMD is usable.

Risks/study notes: on non-AES ARM64, `have_simd()` still returns true, relying on the inner fallback path. The global `aegis128_have_aes_insn` flag is initialized here and consumed by the inner implementation.

## `sources/bpf-next/crypto/aes.c`
Registers the generic AES block cipher transform plus optional AES-based MAC shash algorithms backed by helper libraries. The visible code is a wrapper layer, not a standalone AES implementation.

Important symbols: `crypto_aes_setkey()`, `crypto_aes_encrypt()/decrypt()`, `alg` (the `crypto_alg` for `"aes"` / `"aes-lib"`), and `mac_algs[]` for `cmac(aes)`, `xcbc(aes)`, and `cbcmac(aes)` behind `IS_ENABLED()` guards.

Dependencies include `crypto/aes.h`, `crypto/aes-cbc-macs.h`, `crypto/internal/hash.h`, and library helpers like `aes_preparekey()`, `aes_cmac_*()`, and `aes_xcbcmac_preparekey()`. The file’s behavior is shaped by build-time config for CMAC/XCBC/CCM.

Integration role: provides the generic AES backend many other templates/modes can bind to, and also exposes MAC variants as shash algorithms.

Risks/study notes: the file assumes library key/context alignment constraints with `static_assert`. Registration order matters: the block cipher is registered first, then shashes; failure unwinds both. The copyright year is 2026 in this prompt, which is notable for repository chronology but not functionally relevant.

## `sources/bpf-next/crypto/af_alg.c`
Core PF_ALG socket infrastructure for exposing crypto algorithms to userspace. It implements algorithm-type registration, socket creation/bind/accept, key-setting helpers, SGL lifecycle, wait/wakeup logic, and common send/receive buffer plumbing.

Important symbols: `af_alg_register_type()`, `af_alg_accept()`, `af_alg_sendmsg()`, `af_alg_get_rsgl()`, `af_alg_pull_tsgl()`, `af_alg_alloc_areq()`, and the `alg_proto_ops`/`alg_family`. Key-serial based key loading is optionally supported via the kernel keyring APIs.

Dependencies span sockets, security hooks, user-page pinning, key types, scatterlists, and the per-algorithm `af_alg_type` vtable. All `algif_*` protocol frontends depend on this file.

Risks/study notes: there is a lot of lifetime accounting across parent/accepted sockets, pinned pages, and async request objects. Only one in-flight AIO request is allowed per context. The CMSG parser is strict and rejects unknown `SOL_ALG` controls.

## `sources/bpf-next/crypto/ahash.c`
Implements the asynchronous hash frontend and also adapts shash algorithms into the ahash API. It handles request walking over scatterlists, sync-vs-async behavior, fallback transforms, export/import state, block-only buffering, and registration helpers.

Important symbols: `crypto_hash_walk_first()/done()`, `shash_ahash_update()/finup()/digest()`, `crypto_ahash_*` entry points, `crypto_ahash_init_tfm()`, `crypto_clone_ahash()`, and `ahash_prepare_alg()`. The `CRYPTO_AHASH_ALG_BLOCK_ONLY` path adds a buffered tail byte-count protocol into req/state storage.

Dependencies include scatterwalk, shash infrastructure, fallback allocation, and hash-common helpers from `hash.h`. Integration-wise, this is the central frontend for all async hashes and for shash exposure through AF_ALG.

Risks/study notes: request mutation is complex in block-only and fallback modes. On-stack async requests are rejected. Export/import behavior differs depending on whether the algorithm supports core-state export; unsupported cases are fenced with `CRYPTO_AHASH_ALG_NO_EXPORT_CORE`.

## `sources/bpf-next/crypto/akcipher.c`
Core frontend for asymmetric ciphers (`akcipher`). It provides type registration/allocation plus a synchronous convenience layer that wraps the async request API using an internal request buffer and wait object.

Important symbols: `crypto_akcipher_type`, `crypto_alloc_akcipher()`, `crypto_register_akcipher()`, `crypto_akcipher_sync_encrypt()`, `crypto_akcipher_sync_decrypt()`, and helper `crypto_akcipher_sync_prep()/post()`.

Dependencies include `crypto/internal/akcipher.h`, scatterlists, cryptouser hooks, and generic instance registration. Algorithms missing methods get default `-ENOSYS` stubs for encrypt/decrypt/private-key setting.

Risks/study notes: the type’s `maskset` uses `CRYPTO_ALG_TYPE_AHASH_MASK`, which is a visible oddity and worth cross-checking against headers before modifying this area. The sync helper copies input into a single temporary SG buffer sized to `max(slen,dlen)`, so buffer sizing and overflow checks matter.

## `sources/bpf-next/crypto/algapi.c`
Low-level crypto algorithm registry and template/instance manager. It owns registration, duplicate/conflict checks, self-test larval handling, template lookup, spawn tracking, dependency removal, async queue helpers, and common utility functions like `crypto_inc()`.

Important symbols: `crypto_register_alg()`, `crypto_unregister_alg()`, `crypto_register_template()`, `crypto_register_instance()`, `crypto_grab_spawn()`, `crypto_spawn_tfm()`, `crypto_remove_spawns()`, `crypto_alg_tested()`, and `crypto_check_attr_type()`. The file also initializes proc/self-test startup with `late_initcall`.

Dependencies include the global crypto lists/semaphores from `internal.h`, FIPS/signature checks, workqueues, and the notifier chain used by `cryptomgr`. Every algorithm type and template in this subset integrates through this layer.

Risks/study notes: lifetime and dependency handling are subtle, especially larval/test state and spawn resurrection/removal. FIPS mode can panic on bad module signatures. Template instance teardown is deferred through workqueues once refcounts hit the sentinel state.

## `sources/bpf-next/crypto/algboss.c`
Implements the crypto manager’s background work for template instantiation and self-tests. It reacts to crypto notifier events by spawning kernel threads that either probe templates from larval names or run `alg_test()` on newly registered algorithms.

Important symbols: `cryptomgr_schedule_probe()`, `cryptomgr_probe()`, `cryptomgr_schedule_test()`, `cryptomgr_test()`, and `cryptomgr_notify()`. `cryptomgr_param` parses a template name like `foo(bar,baz)` into synthetic netlink-style attributes for `tmpl->create()`.

Dependencies include notifier registration, kthreads, larval/test machinery from the core registry, and `alg_test()` from elsewhere in the crypto test infrastructure. It is the bridge between algorithm registration and delayed instantiation/self-test execution.

Risks/study notes: template-name parsing is hand-rolled and recursive-parenthesis aware but narrow. Failures are reported by completing the larval with `ERR_PTR(err)`. Self-test execution is conditioned on `CONFIG_CRYPTO_SELFTESTS`.

## `sources/bpf-next/crypto/algif_aead.c`
PF_ALG userspace frontend for AEAD transforms. It maps the AF_ALG TX/RX scatterlist infrastructure to AEAD request construction, including AAD passthrough copying, tag sizing, sync/AIO execution, and no-key child-socket behavior.

Important symbols: `aead_sendmsg()`, `_aead_recvmsg()`, `aead_recvmsg()`, `aead_check_key()`, `aead_accept_parent[_nokey]()`, and the registered `algif_type_aead`. The request path uses `aead_request_set_ad()` and preserves AAD in the destination buffer before crypto processing.

Dependencies include `af_alg.c` helpers, AEAD core APIs, scatterwalk copying, and socket state shared between parent/accepted sockets. Integration role: exposes configured AEAD algorithms through `PF_ALG` type `"aead"`.

Risks/study notes: minimum-data validation is security-sensitive for decrypt because the tag must already be present in TX data. Output truncation logic adjusts how much TX data is consumed when user buffers are smaller than the full result. Only one async request can be in flight through the shared AF_ALG context rules.

## `sources/bpf-next/crypto/algif_hash.c`
PF_ALG userspace frontend for hash/ahash algorithms. It supports incremental hashing across `sendmsg()` calls with `MSG_MORE`, finalization on `recvmsg()`, and state cloning on `accept()`.

Important symbols: `hash_sendmsg()`, `hash_recvmsg()`, `hash_accept()`, `hash_alloc_result()`, and `hash_accept_parent[_nokey]()`. The per-socket context embeds an `ahash_request`, result buffer, and temporary input SGL.

Dependencies include `crypto/hash.h`, `crypto/if_alg.h`, ahash export/import support, and AF_ALG parent/child socket handling. It exposes type `"hash"` to userspace.

Risks/study notes: correctness depends on `ctx->more` tracking and whether a prior result buffer exists. `accept()` exports/imports hash state only when mid-stream; algorithms lacking export/import support would fail here through the ahash layer. Zero-length semantics are explicitly handled.

## `sources/bpf-next/crypto/algif_rng.c`
PF_ALG userspace frontend for RNG algorithms. It supports ordinary `recvmsg()` generation, optional additional-input test mode, and optional entropy injection for CAVP-style testing.

Important symbols: `rng_bind()`, `rng_recvmsg()`, `rng_test_sendmsg()/recvmsg()`, `rng_setkey()` (seed/reset), `rng_setentropy()`, and `rng_accept_parent()`. Parent context owns the RNG and optional entropy buffer; child context references the same RNG state.

Dependencies include `crypto/rng.h`, AF_ALG socket plumbing, capability checks, and `CONFIG_CRYPTO_USER_API_RNG_CAVP` for the testing extensions.

Risks/study notes: generated output is capped to `MAXSIZE` 128 per call in this file. Test-mode entropy/additional-data features are privileged or config-gated and materially change socket ops. Child sockets share RNG state rather than cloning it.

## `sources/bpf-next/crypto/algif_skcipher.c`
PF_ALG userspace frontend for symmetric key ciphers. It builds skcipher requests from AF_ALG SGLs, supports streaming state export/import for multi-part operations, and handles sync/AIO dispatch.

Important symbols: `skcipher_sendmsg()`, `_skcipher_recvmsg()`, `algif_skcipher_export()`, `algif_skcipher_done()`, `skcipher_check_key()`, and `skcipher_accept_parent[_nokey]()`. `CRYPTO_SKCIPHER_REQ_NOTFINAL` and `CRYPTO_SKCIPHER_REQ_CONT` are used to maintain continuation state across calls.

Dependencies include skcipher core APIs, AF_ALG TX/RX management, and transform state export/import support. Integration role: exposes type `"skcipher"` to userspace.

Risks/study notes: partial processing is chunk-size constrained; if more data is expected, only full chunks are processed. Stateful continuation depends on `crypto_skcipher_export()/import()` support and secure handling of `ctx->state`. IV storage is per child socket and copied from control messages via the generic AF_ALG path.
