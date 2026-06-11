## `sources/bpf-next/drivers/crypto/inside-secure/safexcel_cipher.c`
Purpose: core symmetric-crypto frontend for the Inside Secure Safexcel/EIP97/EIP197 engine. It translates Linux `skcipher`/`aead` requests into hardware context words, IV/token layouts, DMA-mapped descriptor chains, and result handling.

Important symbols/configuration:
- `struct safexcel_cipher_ctx`: per-TFM state, including algorithm/mode selection, key material, nonce/counter setup, AEAD/hash metadata, and optional fallback AEAD.
- `struct safexcel_cipher_req`: per-request direction, descriptor count, DMA sg counts, and pending context invalidation state.
- `safexcel_skcipher_iv()`, `safexcel_skcipher_token()`, `safexcel_aead_iv()`, `safexcel_aead_token()`: encode hardware token streams; these are the ABI-critical pieces for descriptor programming.
- `safexcel_context_control()`: emits `control0/control1` based on cipher vs AEAD, XCM/HMAC mode, direction, key size, and algorithm.
- `safexcel_send_req()` and result handlers form the common request path for both skcipher and AEAD.
- Large `safexcel_alg_template` table registers many algorithms: AES/DES/3DES/SM4/ChaCha20 skciphers; authenc HMAC combinations; GCM/CCM; RFC4106/RFC4543/RFC4309 IPsec variants; ChaCha20-Poly1305 and ESP variant.

Dependencies:
- Linux crypto APIs: `skcipher`, `aead`, `authenc`, GCM/CCM/XTS helpers, DES/AES/SM4/ChaCha/Poly1305 primitives.
- DMA and scatterlist APIs.
- Safexcel core helpers from `safexcel.h`: ring management, cache invalidation, result checking, completion, HMAC pad precompute.

Integration role:
- This is the algorithm-registration and request-marshalling layer above the ring/descriptor layer.
- It reuses hash infrastructure indirectly through `safexcel_hmac_setkey()` for authenc/HMAC AEADs.
- It supports hardware cache invalidation sequencing when context records are reused.

Risks:
- Token generation is highly mode-specific and easy to break, especially CCM, GMAC, ESP, and ChaCha20-Poly1305 decrypt paths.
- Endianness is delicate: nonce/counter words, AES-expanded keys, GHASH key storage, CCM length fields.
- CBC IV handling mutates request IVs on encrypt/decrypt; bugs here would be hard to spot.
- Zero-length and AAD-only cases require special dummy descriptors/fallbacks.
- Fallback AEADs reuse request-context memory by embedding a subordinate `aead_request`; sizing and callback wiring are critical.
- Several paths explicitly work around hardware quirks, especially SM4 blocksize validation and small/zero-length Chacha/SM4 AEAD cases.

Study notes:
- Best entry path: `safexcel_queue_req()` -> `*_send()` -> `safexcel_send_req()` -> `safexcel_context_control()`/token builder -> result handler.
- Each `*_cra_init()` specializes the generic context by setting `alg`, `mode`, block size, IV policy, auth/hash mode, and fallback behavior.

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel_hash.c`
Purpose: asynchronous hash/HMAC/MAC driver layer for Safexcel hardware. It manages streaming hash state, block caching, context record reuse/invalidation, fallback algorithms, and Linux `ahash` registrations.

Important symbols/configuration:
- `struct safexcel_ahash_ctx`: per-algorithm context with hardware algorithm ID, HMAC/MAC flags, fallback handles, and precomputed pads/state.
- `struct safexcel_ahash_req`: per-request streaming state: total length, processed length, cached tail blocks, digest mode, intermediate state, DMA bookkeeping, and control booleans (`finish`, `hmac`, `xcbcmac`, `needs_inv`, etc.).
- `safexcel_hash_token()` and `safexcel_context_control()`: encode the hash command descriptors and continuation/finalization state.
- `safexcel_ahash_cache()`, `safexcel_ahash_update()`, `safexcel_ahash_final()`: implement the streaming state machine.
- `__safexcel_hmac_setkey()`/`safexcel_hmac_setkey()`: shared HMAC-pad precompute; this is also consumed by cipher AEAD code.
- Registered algorithms include SHA1/224/256/384/512, MD5, SM3, HMAC variants, CBC-MAC/XCBC/CMAC, SHA3 and HMAC-SHA3.

Dependencies:
- Linux `ahash`/`shash` APIs, AES helpers, hash constants for zero-message digests, DMA and scatterlist APIs.
- Safexcel core APIs for descriptor submission, completion, and context invalidation.
- Fallback crypto implementations, especially for SHA3/HMAC-SHA3 and some MAC setup flows.

Integration role:
- Provides the hardware hash family and the shared HMAC pad-precompute service used by AEAD authenc setup.
- Bridges Linux streaming `ahash` semantics onto the descriptor engine, including export/import state support.

Risks:
- The request state machine is complex: correctness depends on `len`, `processed`, cache contents, and flags staying consistent across update/final/import/export.
- HMAC zero-length handling is special-cased and manually pads a synthetic block.
- SHA3 support is hybrid: hardware fast path for direct non-empty digest, fallback once update/import/export/zero-length cases appear.
- Context invalidation logic compares live context-record contents against desired state; stale or mismatched continuation state can corrupt results.
- CBC-MAC/XCBC/CMAC key derivation and padding are hand-implemented and sensitive to endian/XOR details.

Study notes:
- For normal hashes, follow `*_init()` -> `safexcel_ahash_update()` -> `safexcel_ahash_enqueue()` -> `safexcel_ahash_send_req()` -> `safexcel_handle_req_result()`.
- SHA3 code is worth reading separately because it largely bypasses the normal streaming path once fallback is activated.
- `safexcel_hmac_setkey()` is a cross-file integration point with `safexcel_cipher.c`.

## `sources/bpf-next/drivers/crypto/inside-secure/safexcel_ring.c`
Purpose: low-level descriptor-ring management for Safexcel command/result DMA rings.

Important symbols/configuration:
- `safexcel_init_ring_descriptors()`: allocates coherent memory for command rings, shadow token storage, and result rings; pre-populates command descriptors with shadow-token physical addresses.
- `safexcel_select_ring()`: simple round-robin ring chooser using `atomic_inc_return`.
- `safexcel_ring_next_cwptr()`, `safexcel_ring_next_rwptr()`, `safexcel_ring_next_rptr()`: advance producer/consumer pointers with wraparound and full/empty checks.
- `safexcel_ring_rollback_wptr()`: backs out partially built command/result chains.
- `safexcel_add_cdesc()` and `safexcel_add_rdesc()`: initialize hardware descriptor fields, including mandatory packet length, context pointer, default error assumptions, and token/result metadata.

Dependencies:
- DMA-coherent allocation, spinlock-friendly ring usage, and descriptor layout definitions from `safexcel.h`.

Integration role:
- Shared infrastructure used by both cipher and hash drivers to build hardware work queues.
- Encodes the descriptor ABI expected by the EIP197 firmware/hardware.

Risks:
- Ring full/empty detection depends on pointer arithmetic and offset correctness.
- `packet_length` is forced to `1` for empty input due to hardware hang behavior; callers must preserve that contract.
- Shadow-token pointer setup is one-time; any later overwrite assumptions would break descriptor/token pairing.

Study notes:
- This file is the best place to understand physical ring layout before studying request code in `safexcel_cipher.c` or `safexcel_hash.c`.
- `add_cdesc()` and `add_rdesc()` are the canonical descriptor constructors.

## `sources/bpf-next/drivers/crypto/intel/Kconfig`
Purpose: top-level Intel crypto submenu aggregator.

Important symbols/configuration:
- Includes sub-Kconfig files for `keembay`, `ixp4xx`, `qat`, and `iaa`.

Dependencies:
- Pure Kconfig composition; no code.

Integration role:
- Makes Intel crypto accelerator subdrivers selectable from the kernel config hierarchy.

Risks:
- None in code terms; behavior is entirely delegated to sourced Kconfig files.

Study notes:
- The IAA driver below is only visible to Kconfig through this include chain.

## `sources/bpf-next/drivers/crypto/intel/Makefile`
Purpose: build-system aggregator for Intel crypto drivers.

Important symbols/configuration:
- Always descends into `keembay/` and `ixp4xx/`.
- Conditionally builds `qat/` under `CONFIG_CRYPTO_DEV_QAT`.
- Conditionally builds `iaa/` under `CONFIG_CRYPTO_DEV_IAA_CRYPTO`.

Dependencies:
- Kbuild config symbols.

Integration role:
- Connects Kconfig selections to subdirectory builds.

Risks:
- None beyond normal config/build coupling.

Study notes:
- IAA is not unconditional; it depends on its own config symbol.

## `sources/bpf-next/drivers/crypto/intel/iaa/Kconfig`
Purpose: configuration surface for the Intel IAA compression crypto driver.

Important symbols/configuration:
- `CRYPTO_DEV_IAA_CRYPTO`: tristate driver enable; depends on `CRYPTO_DEFLATE` and `INTEL_IDXD`.
- `CRYPTO_DEV_IAA_CRYPTO_STATS`: optional stats/debug support gated by the main driver symbol.

Dependencies:
- The driver is coupled to both the crypto deflate API and Intel `idxd` support.

Integration role:
- Controls whether the IAA acomp driver and its optional stats object are built.

Risks:
- Stats are opt-in; code using stats helpers must tolerate them being compiled out via Kbuild composition.

Study notes:
- The help text makes clear this is a compression/decompression accelerator exposed through the crypto API, not a general cipher/hash engine.

## `sources/bpf-next/drivers/crypto/intel/iaa/Makefile`
Purpose: Kbuild rules for the IAA crypto driver.

Important symbols/configuration:
- Adds include path into `drivers/dma/idxd` and defines `DEFAULT_SYMBOL_NAMESPACE` as `"IDXD"`.
- Builds `iaa_crypto.o` from `iaa_crypto_main.o` and `iaa_crypto_comp_fixed.o`.
- Adds `iaa_crypto_stats.o` only when `CONFIG_CRYPTO_DEV_IAA_CRYPTO_STATS` is enabled.

Dependencies:
- Tight source-level dependency on internal `idxd` headers/symbol namespace.

Integration role:
- Packages the driver as a composite object and wires optional stats support.

Risks:
- The explicit include path signals reliance on non-UAPI internal `idxd` headers.

Study notes:
- The namespace define aligns with `MODULE_IMPORT_NS("IDXD")` in the main driver.

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto.h`
Purpose: shared internal header for the Intel IAA crypto subdriver.

Important symbols/configuration:
- Operation flags and hardware status/error constants such as `IAA_COMP_FLAGS`, `IAA_DECOMP_FLAGS`, completion timeout, and analytics/buffer-overflow codes.
- Core objects:
  - `struct iaa_wq`: wraps an `idxd_wq` with reference counting, removal state, device backlink, and stats.
  - `struct iaa_device`: per-IAA device with workqueue list, per-mode compression tables, and stats.
  - `struct iaa_device_compression_mode` and `struct iaa_compression_mode`: global mode definitions vs per-device DMA-instantiated mode state.
  - `struct aecs_comp_table_record`: packed hardware AECS layout containing CRC/checksum state, bit accumulator, and Huffman tables.
  - `struct iaa_compression_ctx`: per-TFM runtime mode (`fixed`), verify flag, async mode, and IRQ policy.
- Exports mode-management functions and global device-list state.

Dependencies:
- Linux crypto core, `idxd`, and UAPI IAA structures.

Integration role:
- Central contract between `iaa_crypto_main.c`, fixed-mode table setup, and optional stats code.
- Encodes the driver’s hardware-facing AECS table layout.

Risks:
- `struct aecs_comp_table_record` is hardware ABI; packing/alignment mistakes would break compression.
- Refcount/removal fields in `iaa_wq` are concurrency-sensitive.

Study notes:
- Read this before the `.c` files; it defines the layering between global compression modes, per-device mode instantiations, and per-request runtime context.

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_comp_fixed.c`
Purpose: defines the fixed-Huffman deflate mode used by the IAA compression driver.

Important symbols/configuration:
- `fixed_ll_sym[286]` and `fixed_d_sym[30]`: precomputed literal/length and distance tables for RFC 1951 fixed Huffman mode.
- `init_fixed_mode()`: initializes the AECS compression table state, setting initial CRC/checksum and emitting the fixed-block header bits.
- `iaa_aecs_init_fixed()` / `iaa_aecs_cleanup_fixed()`: register/unregister the `"fixed"` compression mode via the global mode registry.

Dependencies:
- Internal `idxd.h` and `iaa_crypto.h`, especially AECS layout and mode-registration helpers.

Integration role:
- Supplies the only compression mode visible in the provided code, later selected by `IAA_MODE_FIXED` in the main driver.

Risks:
- The Huffman tables and header bit setup are effectively hardware configuration data; silent corruption here would produce invalid deflate streams.
- `num_output_accum_bits` / `output_accum` initialization assumes a specific AECS bitstream encoding contract.

Study notes:
- This file is mostly data plus small registration glue; the actual request execution lives in `iaa_crypto_main.c`.

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_main.c`
Purpose: main Intel IAA crypto driver implementing `acomp` deflate compression/decompression on top of Intel IDXD workqueues.

Important symbols/configuration:
- Global state: `iaa_devices`, per-CPU `wq_table`, enable/registration flags, sync-mode flags, topology counters, and `iaa_compression_modes`.
- Sysfs driver attributes:
  - `verify_compress`: toggle post-compress verification by decompressing and comparing CRC.
  - `sync_mode`: selects `sync`, `async`, or `async_irq`; notably `set_iaa_sync_mode("async")` currently sets `async_mode = false`, same as `sync`, which looks inconsistent with the comment.
- Workqueue/device management: `save_iaa_wq()`, `remove_iaa_wq()`, `rebalance_wq_table()`, `iaa_wq_get()/put()`, per-device compression-mode instantiation.
- Hardware submission paths:
  - `iaa_compress()` and `iaa_decompress()` build and submit `idxd_desc` IAX descriptors.
  - `iaa_desc_complete()` handles async completions and optional verify/decompress fallback.
  - `check_completion()` polls completion records and translates hardware status codes.
- Crypto API binding:
  - `iaa_comp_acompress()` / `iaa_comp_adecompress()` map SGs, choose a workqueue, submit hardware work, and unmap resources.
  - `iaa_acomp_fixed_deflate` registers as async `"deflate"` / `"deflate-iaa"`.

Dependencies:
- IDXD subdriver framework, IAX descriptor/completion structures, scatterlist DMA mapping, crypto `acomp`, NUMA/CPU topology helpers, and optional stats hooks.
- Fixed compression mode registered by `iaa_aecs_init_fixed()`.

Integration role:
- This is the full control-plane and data-plane driver: device probe/remove, per-CPU workqueue balancing, compression-mode lifecycle, hardware submission, completion handling, and crypto algorithm registration.

Risks:
- The `set_iaa_sync_mode()` `"async"` branch appears to disable async behavior instead of enabling submit-and-poll mode; that may be a bug or unfinished implementation.
- DMA mapping requires exactly one SG element for src and dst in the fast path; multi-SG requests are rejected.
- Compression verification remaps buffers with reversed DMA directions; failure handling must keep mappings balanced.
- Removal/refcount logic around `iaa_wq->remove` and async completions is concurrency-heavy.
- On repeated completion timeout, the driver globally disables IAA acceleration.
- Compression modes can only be added/removed while no devices exist; this is enforced but easy to miss when extending the subsystem.

Study notes:
- For data path, follow `iaa_comp_acompress()`/`iaa_comp_adecompress()` -> `iaa_compress()`/`iaa_decompress()` -> `check_completion()` or `iaa_desc_complete()`.
- For control path, follow module init -> fixed-mode registration -> IDXD subdriver probe -> `save_iaa_wq()` -> `rebalance_wq_table()` -> crypto registration.
- The provided code exposes only fixed-Huffman deflate mode; no dynamic Huffman mode is visible here.
