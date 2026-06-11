## `sources/bpf-next/crypto/async_tx/async_xor.c`
- Implements async XOR and XOR-parity-check helpers for the async_tx layer, choosing a DMA engine when `async_tx_find_channel()` finds a `DMA_XOR`/`DMA_XOR_VAL` channel and alignment checks pass, otherwise falling back to CPU `xor_gen()`. Key entry points are exported `async_xor_offs()`, `async_xor()`, and `async_xor_val_offs()`; `do_async_xor()` chunks requests by `dma->max_xor`, maps pages through `dmaengine_unmap_data`, and chains descriptors with `ASYNC_TX_FENCE`/callback handling.
- Integration is with RAID/parity code that wants page-based XOR without caring whether work is offloaded. Risks/study notes: `submit` is mutated in-place across chunked submissions, DMA submission retries busy-spin until a descriptor appears, sync fallback assumes destination placement/flags (`ASYNC_TX_XOR_DROP_DST`, `ASYNC_TX_XOR_ZERO_DST`) are correct, and `src_list` may be temporarily overwritten unless `submit->scribble` is provided.

## `sources/bpf-next/crypto/async_tx/raid6test.c`
- Self-test module for asynchronous RAID-6 recovery paths. It allocates `NDISKS+3` pages, fills data with `get_random_bytes()`, generates initial syndrome via `async_gen_syndrome()`, then exercises `async_xor()`, `async_raid6_datap_recov()`, `async_raid6_2data_recov()`, and `async_syndrome_val()` across selected disk-count corner cases and all two-disk failure pairs.
- Its role is validation of async_tx RAID-6 recovery behavior, especially DMA-continuation edge cases called out in comments for 4/5, 11/12, 24, and full-`NDISKS` tests. Risks/study notes: timeouts are only logged, module init always returns `0` after running tests, and correctness hinges on page content comparisons plus syndrome revalidation rather than richer diagnostics.

## `sources/bpf-next/crypto/authenc.c`
- Defines the `authenc` AEAD template used by IPsec-style “authenticate then encrypt” composition over an `ahash` plus `skcipher`. Core pieces are `crypto_authenc_extractkeys()` for RTA-encoded split keys, `crypto_authenc_setkey()`, `crypto_authenc_encrypt()`/`decrypt()`, request-private tail layout via `authenc_instance_ctx.reqoff`, and template construction in `crypto_authenc_create()`.
- Integration is through the Crypto API template registry; instances are named `authenc(<auth>,<enc>)` and inherit sizes/priority from children. Risks/study notes: integrity is verified before decryption tail processing, the code carefully suppresses duplicate completion on async callbacks, and key parsing is strict about netlink attribute sizing/alignment to avoid ambiguous layout bugs.

## `sources/bpf-next/crypto/authencesn.c`
- Variant of `authenc` for IPsec extended sequence numbers, registered as `authencesn`. It keeps the same auth+encrypt composition model but rewrites associated data layout around the high 32 bits of the ESN using `crypto_authenc_esn_genicv()` and `crypto_authenc_esn_decrypt()`, with authsize validation in both `setauthsize` and template creation.
- Its integration role is RFC-style ESN handling without requiring callers to manually reshuffle the sequence number fields. Risks/study notes: the code mutates scatterlist-visible data in place while computing/verifying ICVs, requires `assoclen >= 8`, and has distinct in-place versus separate-src/dst paths that are easy to get wrong when auditing buffer semantics.

## `sources/bpf-next/crypto/blake2b.c`
- Registers four `shash` algorithms, `blake2b-160/256/384/512`, as thin wrappers over the library functions in `<crypto/blake2b.h>`. `blake2b_tfm_ctx` stores an optional key, `crypto_blake2b_setkey()` enforces `BLAKE2B_KEY_SIZE`, and init/update/final/digest map directly to `blake2b_*()` helpers.
- This is a library-backed Crypto API adapter with optional keyed hashing via `CRYPTO_ALG_OPTIONAL_KEY`. Risks/study notes: there is no explicit key zeroization on tfm teardown, algorithm variants differ only by registered digest size, and correctness relies almost entirely on the underlying generic BLAKE2b implementation.

## `sources/bpf-next/crypto/blowfish_common.c`
- Contains Blowfish shared constants and key schedule logic for generic/asm implementations. `bf_pbox`/`bf_sbox` embed the standard tables, `encrypt_block()` performs endian-agnostic raw round processing over two `u32`s, and exported `blowfish_setkey()` expands the user key into `struct bf_ctx` P/S boxes.
- Integration role is “common backend” for concrete cipher registrations elsewhere. Risks/study notes: `blowfish_setkey()` assumes valid nonzero `keylen` from higher layers, explicitly skips weak-key checks, and key expansion is expensive because it repeatedly re-encrypts zero blocks to derive all subkeys.

## `sources/bpf-next/crypto/blowfish_generic.c`
- Registers the `blowfish` block cipher as `blowfish-generic` using the shared `struct bf_ctx` and `blowfish_setkey()`. `bf_encrypt()`/`bf_decrypt()` are straightforward ECB single-block transforms with big-endian block marshaling through `get_unaligned_be32()`/`put_unaligned_be32()`.
- This file is the actual Crypto API cipher frontend for Blowfish. Risks/study notes: only single-block primitives live here, mode composition is external, and decryption relies on reversed P-array traversal rather than separate decryption subkeys.

## `sources/bpf-next/crypto/bpf_crypto_skcipher.c`
- Registers BPF-facing symmetric-key cipher support by filling a `struct bpf_crypto_type` named `"skcipher"` with wrappers around the lightweight skcipher API: alloc/free, `has_algo`, `setkey`, encrypt/decrypt, IV/state size, and flags.
- Integration is with the BPF crypto subsystem via `bpf_crypto_register_type()`. Risks/study notes: this is intentionally thin glue with no policy beyond selecting `CRYPTO_ALG_TYPE_LSKCIPHER`, so feature/flag semantics and safety largely depend on the underlying lskcipher algorithms.

## `sources/bpf-next/crypto/camellia_generic.c`
- Full generic Camellia block cipher implementation: S-box tables, key schedule generation for 128/192/256-bit keys (`camellia_setup128/192/256()`), Feistel/FL macros, and single-block encrypt/decrypt routines registered as `camellia-generic`. `camellia_ctx` caches `key_length` plus the precomputed `key_table`.
- Integration role is the software fallback/reference cipher for the Crypto API. Risks/study notes: the code is macro-heavy and table-driven, 192-bit keys are expanded by complementing the high half per spec, and correctness auditing should focus on subkey indexing (`SUBKEY_*`) and the whitening/word-swap conventions at function boundaries.

## `sources/bpf-next/crypto/cast5_generic.c`
- Generic CAST-128/CAST5 cipher implementation with RFC2144-style round functions, additional S-box tables (`s5`-`sb8`), key schedule generation, and exported helpers `__cast5_encrypt()`, `__cast5_decrypt()`, and `cast5_setkey()`. The `rr` field in `struct cast5_ctx` selects the reduced 12-round variant for keys `<= 80` bits.
- Integration is as `cast5-generic` plus exported core functions that other code can reuse. Risks/study notes: round count depends on key length, key bytes are padded with zeros before schedule generation, and the dense macroized key schedule is the main place to study for maintenance or verification.

## `sources/bpf-next/crypto/cast6_generic.c`
- Generic CAST-256/CAST6 implementation: uses shared CAST S-boxes, local round constants `Tm`/`Tr`, key expansion via `W()`, and quad-round encrypt/decrypt via `Q()`/`QBAR()`. Exports `__cast6_setkey()`, `cast6_setkey()`, `__cast6_encrypt()`, and `__cast6_decrypt()`, then registers `cast6-generic`.
- Its role is the software CAST6 block cipher provider. Risks/study notes: key length must be 32-bit aligned, encryption/decryption are symmetric only through carefully ordered `Q`/`QBAR` application, and maintenance requires tracking the spec’s “forward/reverse octave” terminology against the code’s state layout.

## `sources/bpf-next/crypto/cast_common.c`
- Provides the shared visible lookup tables `cast_s1` through `cast_s4` used by both CAST5 and CAST6 implementations. The file is data-only aside from module metadata and `EXPORT_SYMBOL_GPL()` declarations.
- Integration is purely as a common table object to avoid duplication across CAST implementations. Risks/study notes: no control flow here, but ABI-wise these exported tables are link-time dependencies for the CAST generic modules.

## `sources/bpf-next/crypto/cbc.c`
- Implements the `cbc` lskcipher template by wrapping an underlying block cipher with CBC chaining for both in-place and out-of-place paths. `crypto_cbc_encrypt_*()` XOR plaintext with IV/previous ciphertext, decrypt paths restore prior ciphertext as the next IV, and `crypto_cbc_create()` rejects non-power-of-two block sizes or child algorithms with internal state.
- Integration is through template instantiation (`cbc(<cipher>)`) in the lskcipher framework. Risks/study notes: partial trailing bytes are only tolerated when not marked `CRYPTO_LSKCIPHER_FLAG_FINAL`, in-place decrypt walks backward to preserve chaining state, and correctness depends on the child being a stateless block primitive.

## `sources/bpf-next/crypto/ccm.c`
- Large CCM implementation plus related templates `cbcmac`, `ccm_base`, `ccm`, and `rfc4309`. Core AEAD flow is `crypto_ccm_auth()` for CBC-MAC formatting and hashing, CTR-mode encryption/decryption in `crypto_ccm_encrypt()`/`decrypt()`, RFC4309 nonce/AAD adaptation in the wrapper child, and a local `cbcmac` shash built on top of a block cipher.
- Integration role is the standard CCM AEAD stack for generic ciphers and the IPsec-specific RFC4309 profile. Risks/study notes: IV format validation (`1 <= L' <= 7`), MAC input padding and associated-data length encoding are subtle, `req->iv` is modified in-place during CCM setup, and several templates enforce child-name compatibility by string inspection.

## `sources/bpf-next/crypto/chacha.c`
- Registers `chacha20`, `xchacha20`, and `xchacha12` skciphers as wrappers around the library ChaCha routines. `chacha_setkey()` loads a 256-bit key into `chacha_ctx`, `chacha_stream_xor()` uses `skcipher_walk`, and `crypto_xchacha_crypt()` derives a subkey with `hchacha_block()` before constructing the final 128-bit IV.
- Integration is as software stream-cipher backends with blocksize `1` and chunk size `CHACHA_BLOCK_SIZE`. Risks/study notes: encrypt/decrypt are identical XOR streams, `skcipher_walk_done()` only processes full blocks except at the tail, and XChaCha IV slicing is easy to misread without following the comments carefully.

## `sources/bpf-next/crypto/chacha20poly1305.c`
- Implements RFC7539-style ChaCha20-Poly1305 AEAD templates `rfc7539` and `rfc7539esp`. The flow is explicit: optionally encrypt/decrypt payload with ChaCha (`chacha_encrypt()`/`decrypt()`), derive the one-time Poly1305 key by running block counter 0 (`poly_genkey()`), hash AAD/ciphertext in `poly_hash()`, and append or verify the 16-byte tag.
- Integration is via AEAD template composition over a ChaCha skcipher plus the named Poly1305 dependency check. Risks/study notes: `assoclen` is adjusted for the ESP 8-byte IV variant, tag verification happens after decryption in the async path, and the implementation reuses request memory aggressively through a packed request context.

## `sources/bpf-next/crypto/cipher.c`
- Core helper layer for single-block `crypto_cipher` users. It validates key size in `crypto_cipher_setkey()`, handles unaligned key buffers via `setkey_unaligned()`, wraps encrypt/decrypt-one operations with temporary aligned storage in `cipher_crypt_one()`, and provides `crypto_clone_cipher()` for state cloning when the algorithm has no `cra_init`.
- Integration is internal Crypto API plumbing, exported in the `CRYPTO_INTERNAL` namespace for other wrappers/modes. Risks/study notes: alignment handling is performance-motivated but security-relevant, cloning is intentionally limited, and callers rely on these helpers to hide arch-specific alignment constraints.

## `sources/bpf-next/crypto/cmac.c`
- Implements the `cmac` shash template on top of a block cipher. `crypto_cmac_digest_setkey()` encrypts the zero block and derives CMAC subkeys (`K1`, `K2`) in GF(2^64) or GF(2^128), while update/final logic maintains the previous block state and applies padding plus the appropriate subkey in `crypto_cmac_digest_finup()`.
- Integration is template-based (`cmac(<cipher>)`) and supports only 8- or 16-byte block ciphers. Risks/study notes: subkeys are stored inline after `cmac_tfm_ctx`, finalization depends on whether the last block is complete, and clone support uses `crypto_clone_cipher()` so it inherits that helper’s restrictions.

## `sources/bpf-next/crypto/compress.h`
- Local internal header for compression support. It declares `crypto_init_scomp_ops_async()` and `comp_prepare_alg()`, and forward-declares `struct acomp_req` and `struct comp_alg_common` while pulling in `internal.h`.
- Its integration role is ABI/internal build glue for the crypto compression code in this directory. Risks/study notes: no implementation is present here, so this file is mainly useful for mapping cross-file dependencies and the expected initialization surface.

## `sources/bpf-next/crypto/crc32.c`
- Registers a `crc32` shash wrapper around `crc32_le()`. Context state is just a `u32` seed/key; `crc32_cra_init()` defaults it to `0`, `crc32_setkey()` allows custom initial accumulators, and final output is little-endian without the usual final XOR.
- Integration is as a lightweight checksum algorithm in the Crypto API. Risks/study notes: semantics differ from many user-space CRC32 conventions because there is no default `~0` seed and no final inversion, so callers must know the exact policy they need.

## `sources/bpf-next/crypto/crc32c.c`
- Similar wrapper for Castagnoli CRC-32C, registered as `crc32c`. It stores an initial key/seed in `struct chksum_ctx`, updates with `crc32c()`, and returns `~crc` on finalization/digest, with `crc32c_cra_init()` defaulting the seed to `~0`.
- Integration is checksum-as-shash for kernel consumers expecting CRC32C semantics. Risks/study notes: behavior differs from `crc32.c` in both default seed and final XOR policy, so the two wrappers are not interchangeable despite near-identical structure.

## `sources/bpf-next/crypto/cryptd.c`
- Implements `cryptd`, the software async wrapper daemon for lskcipher, ahash, and AEAD algorithms. It maintains per-CPU queues serviced by a workqueue, wraps child sync algorithms in async Crypto API instances, and exports helper alloc/free APIs for `cryptd_aead`; key pieces are queue management, request rewrapping, refcounted lifetime handling, and per-type template creation.
- Integration role is to make synchronous software algorithms look asynchronous for callers or subsystem layering. Risks/study notes: request completion rewrites callbacks/data fields, BH locking plus workqueue handoff is subtle, refcounting defers tfm freeing until queued work drains, and the wrapper intentionally refuses to wrap already-async algorithms.

## `sources/bpf-next/crypto/crypto_engine.c`
- Generic hardware crypto engine framework: owns a software queue, kthread worker, request pump, request transfer/finalize helpers for AEAD/ahash/akcipher/kpp/skcipher, and registration helpers for engine-backed algorithms. `crypto_pump_requests()` drives `do_one_request()` callbacks from the algorithm’s embedded `crypto_engine_op`, with optional retry support and backlog notification.
- Integration is for hardware drivers that want common queueing and scheduling instead of hand-rolled async handling. Risks/study notes: stopping the engine polls with sleeps and may fail `-EBUSY`, retry-versus-no-retry changes request ownership semantics materially, and `crypto_finalize_request()` must be paired correctly by drivers to avoid wedging `cur_req` or the pump.

## `sources/bpf-next/crypto/crypto_null.c`
- Registers null algorithms for hashing, block cipher, and skcipher use cases: `digest_null`, `cipher_null`, and `ecb(cipher_null)`. All setkey/init/update/final paths are effectively no-ops, while cipher operations simply copy input to output.
- Integration is mostly for IPsec/testing/debug scenarios that need a formally registered “do nothing” primitive. Risks/study notes: these algorithms provide no security by design, the skcipher path only copies when buffers differ, and module init has a staged registration/unwind path because it publishes three separate algorithms.
