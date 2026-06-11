## `sources/bpf-next/drivers/crypto/aspeed/aspeed-acry.c`
- Purpose: AST2600 ACRY RSA accelerator driver implementing Linux `akcipher` `"rsa"` with `crypto_engine` queuing, DMA-fed operand staging, interrupt completion, and software fallback for oversized keys.
- Important symbols/configuration: register block macros for trigger/DMA/key length/status; `ASPEED_ACRY_RSA_MAX_KEY_LEN` = 512 bytes (4096-bit max); `aspeed_acry_dev` owns MMIO, AHBC regmap, DMA buffer, SRAM mapping tables, engine, and tasklet; `aspeed_acry_ctx` stores parsed RSA key parts plus fallback tfm.
- Dependencies: Linux crypto RSA parsing (`rsa_parse_{pub,priv}_key`), `crypto_engine`, scatterwalk, DMA API, `syscon`/`regmap` to toggle AHBC SRAM protection, platform IRQ/clock/of glue.
- Integration role: binds to `"aspeed,ast2600-acry"`, registers one async `"aspeed-rsa"` algorithm, maps host-order modulus/exponent/data into the hardware SRAM layout, then copies result back from mapped SRAM on IRQ/tasklet completion.
- Risks: `aspeed_acry_rsa_exit_tfm()` frees only the fallback tfm and never calls `aspeed_rsa_key_free()`, so copied key material appears leaked and not wiped on tfm teardown; repeated `setkey` also does not free prior `n/e/d` first; decrypt path validates `ctx->d` but copies from `ctx->key.d`, which is inconsistent with the duplicated sensitive buffers; helper functions use `static` scratch buffers, which are shared across all devices/requests and are risky under cross-device concurrency.
- Study notes: the core hardware quirk is the custom SRAM index mapping built by `aspeed_acry_sram_mapping()` and then consumed by `aspeed_acry_rsa_ctx_copy()`, `aspeed_acry_rsa_sg_copy_to_buffer()`, and `aspeed_acry_rsa_transfer()`; request flow is `encrypt/decrypt -> handle_queue -> do_request -> rsa_trigger -> IRQ -> tasklet -> rsa_transfer -> finalize`.

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace-crypto.c`
- Purpose: skcipher frontend for the Aspeed HACE block, covering AES/DES/3DES ECB/CBC on all supported chips and CTR modes on AST2600.
- Important symbols/configuration: request context `aspeed_cipher_reqctx` carries `enc_cmd` plus fallback request; `aspeed_hace_skcipher_trigger()` writes context and IV, then chooses AST2600 SG mode (`aspeed_sk_start_sg`) versus older bounce-buffer mode (`aspeed_sk_start`); `aspeed_crypto_algs` and `aspeed_crypto_algs_g6` define the registered algorithms.
- Dependencies: `aspeed-hace.h` register bits, Linux `skcipher` internals, `crypto_engine`, scatterlists, DMA mapping, AES/DES helpers (`aes_expandkey`, DES weak-key verification).
- Integration role: invoked from the shared HACE platform driver; it registers algorithms into the crypto API and reuses the common `aspeed_hace_dev` crypto engine/tasklet/IRQ plumbing from `aspeed-hace.c`.
- Risks: AST2500 fallback is only triggered for zero-length or block-misaligned requests, so large aligned requests still rely on the local copy buffer path and its buffer sizing from the shared device setup; SG descriptor building truncates lengths to `u32`; IV save/restore offsets are hardware-layout-sensitive and easy to break if context format changes.
- Study notes: AST2600 path is materially different: it enables `HACE_CMD_DES_SG_CTRL | HACE_CMD_SRC_SG_CTRL | HACE_CMD_AES_KEY_HW_EXP | HACE_CMD_MBUS_REQ_SYNC_EN`, DMA-maps source/destination SGs directly, and completes via `aspeed_sk_transfer_sg()` instead of bounce-buffer copyback.

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace-hash.c`
- Purpose: async hash driver for HACE SHA1/SHA224/SHA256 on all supported chips plus SHA384/SHA512 on AST2600, with export/import state support and fallback when a hardware step cannot proceed.
- Important symbols/configuration: fixed IV tables for each SHA family; `aspeed_sham_reqctx` tracks digest buffer, counters, flags, SG walk position, and padding scratch; `SHA_FLAGS_FINUP` distinguishes final-padding handling; AST2600 selects SG-list DMA preparation via `aspeed_ahash_dma_prepare_sg()`.
- Dependencies: `aspeed-hace.h` hash command bits, `crypto_engine`, `ahash` internals, scatterwalk, DMA API, SHA constants from `<crypto/sha*.h>`.
- Integration role: provides HACE hash algorithms to the shared HACE core, chunking large requests through repeated hardware launches while preserving intermediate digest state in `rctx->digest`.
- Risks: fallback path depends on correct `export/import` round-tripping of internal state and only covers the remaining unprocessed tail; DMA prep maps digest and optional padding buffers per chunk, so failure handling/unmap symmetry is important; AST2600 SG mode caps SG descriptors by the fixed source buffer size, so oversized SG lists are partially processed and rolled into repeated updates.
- Study notes: the interesting design point is incremental hashing without hardware context save registers: after each hardware run, the digest buffer becomes the next run’s initial state, and final padding is synthesized in software by `aspeed_ahash_fill_padding()`.

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace.c`
- Purpose: common platform driver for Aspeed HACE, owning MMIO, IRQ, clocks, shared DMA buffers, crypto engines, tasklets, and algorithm registration.
- Important symbols/configuration: OF matches map AST2500 to version `5` and AST2600 to `6`; `aspeed_hace_irq()` demultiplexes `HACE_HASH_ISR` and `HACE_CRYPTO_ISR`; probe allocates hash source buffer, cipher context buffer, cipher source buffer, and AST2600 destination-SG buffer.
- Dependencies: `aspeed-hace.h`, `crypto_engine`, platform/clock/IRQ/device-tree helpers, coherent DMA allocation.
- Integration role: this is the top-level device binding for both HACE hash and symmetric crypto subdrivers; submodules register algorithms through `aspeed_register_hace_{hash,crypto}_algs()`.
- Risks: teardown in `aspeed_hace_remove()` calls `crypto_engine_exit()` through `crypto_engine_exit(hace_dev->crypt_engine_hash)` and `...crypto`, but the local variable name `crypto_engine` can visually obscure which engine is being torn down; all sub-algorithms share fixed-size coherent buffers, so throughput and maximum in-flight work are serialized by design.
- Study notes: the file is mostly lifecycle plumbing; real algorithm behavior lives in `aspeed-hace-crypto.c` and `aspeed-hace-hash.c`, which depend on the tasklet `resume` callback pattern established here.

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace.h`
- Purpose: shared register/bitfield definitions and core data structures for the Aspeed HACE crypto and hash drivers.
- Important symbols/configuration: MMIO offsets for crypto and hash engines; command bit macros for AES/DES modes, SG controls, interrupt enables, and hash algorithm selection; fixed DMA buffer sizes (`0xa000` for crypto/hash source and destination SG storage); `AST2500_VERSION`/`AST2600_VERSION` enum.
- Dependencies: Linux crypto types (`skcipher`, `ahash`, `crypto_engine`), DMA/IRQ/kernel primitive headers.
- Integration role: provides the ABI between `aspeed-hace.c`, `aspeed-hace-crypto.c`, and `aspeed-hace-hash.c`, especially shared device state (`aspeed_hace_dev`) and per-engine runtime state (`aspeed_engine_hash`, `aspeed_engine_crypto`).
- Risks: structure layout is part of the internal contract across multiple translation units; buffer-size constants directly bound descriptor count and maximum bounce-buffer payload, so changing them has cross-file implications.
- Study notes: `HACE_CMD_IV_REQUIRE` is the key convenience macro for deciding when IV save/restore is necessary; `aspeed_sg_list` is the hardware SG descriptor format used by AST2600 fast paths.

## `sources/bpf-next/drivers/crypto/atmel-aes-regs.h`
- Purpose: pure register-definition header for the Atmel AES engine, covering control/mode/status registers, key/data/IV windows, GCM/XTS/EMR extensions, and hardware version offset.
- Important symbols/configuration: `AES_MR_*` mode bits encode cipher direction, key size, opmode, and transfer mode; `AES_INT_DATARDY`, `AES_INT_TAGRDY`, and underrun status codes drive IRQ handling; GCM-specific offsets (`AES_AADLENR`, `AES_CLENR`, `AES_GHASHR`, `AES_TAGR`, `AES_GCMHR`) and XTS tweak registers (`AES_TWR`, `AES_ALPHAR`) reveal feature breadth.
- Dependencies: standard bit macros only.
- Integration role: consumed by `atmel-aes.c` as the hardware programming interface.
- Risks: several macros encode literal field positions with no type safety; misuse of `*_MASK`/`*_OFFSET` pairs would silently program wrong modes.
- Study notes: the presence of `AES_MR_OPMOD_GCM`, `AES_MR_OPMOD_XTS`, and `AES_EMR_*` explains why the implementation file supports AEAD GCM and SPLIP authenc on newer revisions.

## `sources/bpf-next/drivers/crypto/atmel-aes.c`
- Purpose: full Atmel AES accelerator driver implementing async skcipher (`ecb/cbc/ctr/xts`) and AEAD (`gcm`, optional `authenc(hmac(...),cbc(aes))`) with CPU, PDC/DMA, and crypto-queue scheduling paths.
- Important symbols/configuration: `atmel_aes_dev` holds queue state, DMA channels, bounce buffer, tasklets, and capability bits; `atmel_aes_base_ctx` plus specialized CTR/GCM/XTS/authenc contexts encode per-algorithm behavior; capability detection comes from `AES_HW_VERSION` and gates GCM/XTS/authenc registration.
- Dependencies: Linux crypto skcipher/aead APIs, DMAengine, scatterwalk, clock/IRQ/platform glue, `atmel-aes-regs.h`, and optional `atmel-authenc.h` SHA cooperation.
- Integration role: top-level hardware AES provider for Atmel SoCs, exposing multiple algorithms under `/proc/crypto` and coordinating with the separate Atmel SHA driver for SPLIP-style authenticated encryption.
- Risks: queueing is single-device and stateful, so correctness depends on `dd->flags`, `dd->resume`, and `dd->is_async` transitions; alignment adjustment temporarily mutates SG lengths in-place and must be restored correctly; GCM has multiple staged subflows and a documented hardware corner case when both message and AAD are empty; authenc relies on cross-device coordination with SHA ownership flags.
- Study notes: the major architectural split is CPU path vs DMA path chosen by `ATMEL_AES_DMA_THRESHOLD`, with CTR and GCM layering additional fragmentation/state machines on top; XTS uses hardware tweak support but falls back for ciphertext stealing cases where length is not block-aligned.

## `sources/bpf-next/drivers/crypto/atmel-authenc.h`
- Purpose: small interface header for the Atmel AES/SHA cooperation used to implement `authenc(hmac(...),cbc(aes))` via the SHA engine’s HMAC support.
- Important symbols/configuration: declares `atmel_sha_authenc_ctx`, callback type `atmel_aes_authenc_fn_t`, spawn/free/setkey/schedule/init/final/abort entry points, and pulls in SHA flag definitions from `atmel-sha-regs.h`.
- Dependencies: only active when `CONFIG_CRYPTO_DEV_ATMEL_AUTHENC` is enabled; depends on crypto authenc/hash headers and the SHA register header.
- Integration role: decouples `atmel-aes.c` from the internals of `atmel-sha.c` while still letting AES borrow SHA for protocol-layer auth.
- Risks: this is an internal subsystem contract, not a generic API; callback semantics include both status and async/sync origin, so mismatched implementations would break completion behavior.
- Study notes: the header makes clear that authenc support is implemented by composing two hardware blocks rather than by a monolithic AES AEAD engine.

## `sources/bpf-next/drivers/crypto/atmel-ecc.c`
- Purpose: crypto `kpp` driver that exposes hardware-backed `ecdh-nist-p256` using an Atmel/Microchip secure element over I2C, with software fallback for unsupported cases.
- Important symbols/configuration: `atmel_ecdh_ctx` stores bound I2C client, fallback tfm, generated public key, curve id, and a fallback flag; `set_secret()` generates a device-held private key when `params.key_size == 0`, otherwise routes to fallback; `compute_shared_secret()` enqueues asynchronous I2C work.
- Dependencies: Linux `kpp`/`ecdh` APIs, `atmel-i2c.h` command helpers and workqueue transport, I2C driver core.
- Integration role: registers one `kpp_alg` on each probed secure-element client and load-balances tfm allocation across all available I2C devices via `driver_data.i2c_client_list`.
- Risks: `remove()` cannot prevent unbind while tfms are active and explicitly warns about expected memory corruption if that happens; only NIST P-256 and device-generated private keys use hardware, so caller behavior affects whether secrets ever leave the secure element; public key storage is caller-visible shared state and the comments warn against calling `set_secret()` concurrently with active operations.
- Study notes: the driver is intentionally thin because most device transport, framing, and serialization live in `atmel-i2c.c`; this file’s main logic is policy selection between secure-element and software ECDH.

## `sources/bpf-next/drivers/crypto/atmel-i2c.c`
- Purpose: shared transport layer for Atmel/Microchip secure-element devices over I2C, including command framing, CRC generation, wake/sleep sequencing, synchronous send/receive, and asynchronous workqueue dispatch.
- Important symbols/configuration: `atmel_i2c_checksum()` implements the device CRC16 with bit-reversed output; exported command builders cover config read, OTP read, random, GenKey, and ECDH; `device_sanity_check()` rejects devices whose configuration/data zones are unlocked.
- Dependencies: I2C core, CRC16 helpers, workqueues, device properties/ACPI bus speed lookup, `atmel-i2c.h`.
- Integration role: reused by both the ECC KPP driver and the SHA204A HWRNG/OTP driver; it serializes device access with a per-client mutex and hides wake-token timing constraints.
- Risks: `atmel_i2c_send_receive()` sleeps and holds the client mutex across wake, command send, execution delay, response receive, and sleep; the workqueue is global, so device operations across clients share execution infrastructure; sanity check only reads lock bytes and does not validate response CRC explicitly in visible code.
- Study notes: the exported async API is simple: callers allocate `atmel_i2c_work_data`, fill or initialize `cmd`, then `atmel_i2c_enqueue()` and receive the final status via callback.

## `sources/bpf-next/drivers/crypto/atmel-i2c.h`
- Purpose: protocol/header definitions for the Atmel secure-element I2C stack.
- Important symbols/configuration: packet layout constants (`WORD_ADDR_SIZE`, `CRC_SIZE`, `CMD_OVERHEAD_SIZE`), secure-element sizes (`ATMEL_ECC_NIST_P256_N_SIZE`, `ATMEL_ECC_PUBKEY_SIZE`), command opcodes/counts/latencies, wake timing constants, and the packed `struct atmel_i2c_cmd`.
- Dependencies: kernel types, hwrng type, scatterlist references via function prototypes.
- Integration role: shared ABI for `atmel-i2c.c`, `atmel-ecc.c`, and `atmel-sha204a.c`; also defines per-client private state and asynchronous work item structure.
- Risks: `struct atmel_i2c_cmd` is packed and mixes transport payload with runtime metadata (`msecs`, `rxsize`), so care is required not to transmit the tail fields accidentally; hard-coded slot/address constants embed device provisioning assumptions.
- Study notes: `tfm_count` serves two roles across users: secure-element tfm load balancing in ECC and single-read throttling for SHA204A RNG.

## `sources/bpf-next/drivers/crypto/atmel-sha-regs.h`
- Purpose: register-definition header for the Atmel SHA engine, including digest/data windows, control/mode/status registers, PDC DMA registers, version register, and shared flag aliases for algorithm/HMAC selection.
- Important symbols/configuration: `SHA_MR_ALGO_*`, `SHA_MR_HMAC`, `SHA_MR_UIHV/UIEHV`, interrupt bits, and `SHA_FLAGS_*` aliases reused as software mode encodings by `atmel-sha.c` and authenc integration.
- Dependencies: `GENMASK` for field masks.
- Integration role: hardware ABI for the Atmel SHA driver and the internal AES-authenc bridge.
- Risks: software reuses hardware-mode bits as internal flags, which is efficient but makes correctness sensitive to bit allocation.
- Study notes: the presence of both `UIHV` and `UIEHV` hooks explains how newer revisions can restore intermediate hash state and support hardware HMAC initialization.

## `sources/bpf-next/drivers/crypto/atmel-sha.c`
- Purpose: Atmel SHA accelerator driver implementing async SHA1/SHA224/SHA256/SHA384/SHA512 and optional HMAC variants, with CPU, PDC, or DMA data paths plus an internal service API for AES authenc.
- Important symbols/configuration: `atmel_sha_reqctx` carries digest state, counters, buffer, DMA address, SG walk state, and mode flags; `atmel_sha_dev` owns queue/tasklets/DMA channel and feature caps; capability detection from `SHA_HW_VERSION` governs SHA224, SHA384/512, UIHV restore, DMA, and HMAC availability.
- Dependencies: Linux `ahash` API, DMAengine, scatterwalk, clock/IRQ/platform glue, SHA constants, and optional `atmel-authenc.h`.
- Integration role: standalone hash provider and the backend for `atmel_sha_authenc_*` helpers consumed by `atmel-aes.c` to implement combined authenc offload.
- Risks: request sequencing is intricate, especially around `SHA_FLAGS_RESTORE`, `SHA_FLAGS_PAD`, `SHA_FLAGS_FINUP`, and async completion; some paths mutate SG lengths for DMA alignment and must restore them; hardware without UIHV cannot safely preserve partial hash state for concurrent requests, and the comments explicitly warn about this limitation.
- Study notes: there are effectively three layers here: normal hash queueing, HMAC precomputation (`ipad`/`opad` hashed in hardware), and the exported authenc bridge that lets AES acquire SHA, preload HMAC state, hash AAD/plaintext, and hand back the digest.

## `sources/bpf-next/drivers/crypto/atmel-sha204a.c`
- Purpose: I2C driver for ATSHA204/A devices providing a low-quality hardware RNG interface and a sysfs OTP dump view, built on the shared `atmel-i2c` transport.
- Important symbols/configuration: `atmel_sha204a_rng_read()` supports blocking and single-in-flight nonblocking reads; `otp_show()` iterates the entire 64-byte OTP zone via repeated 4-byte reads and exposes it under sysfs group `atsha204a/otp`; RNG quality is explicitly set to `1`.
- Dependencies: hwrng API, sysfs, I2C core, workqueues, `atmel-i2c.h`.
- Integration role: a second user of the shared secure-element transport layer, separate from the ECC KPP driver, oriented around entropy and device inspection rather than crypto transforms.
- Risks: nonblocking RNG path stores pending work in `rng->priv`, which is manually freed on remove; entropy quality is intentionally very low per the cited cryptography review; OTP contents are exposed verbatim to userspace.
- Study notes: unlike `atmel-ecc.c`, this driver does not register a crypto algorithm; it is a miscellaneous hardware-service wrapper around the same command/response transport.

## `sources/bpf-next/drivers/crypto/atmel-tdes-regs.h`
- Purpose: register-definition header for the Atmel TDES/DES engine, covering control/mode/status registers, key/data/IV registers, PDC DMA offsets, and versioning.
- Important symbols/configuration: `TDES_MR_*` fields select DES vs TDES vs XTEA, key mode, transfer mode, opmode, and feedback segment size; `TDES_INT_*` status bits and `TDES_PTCR_*` DMA controls define interrupt and PDC behavior.
- Dependencies: none beyond preprocessor constants.
- Integration role: visible here as a hardware description header; no matching implementation file is included in this work item.
- Risks: as with the AES/SHA register headers, these raw bit macros are easy to misuse without helper wrappers.
- Study notes: the presence of XTEA mode and PDC registers indicates this block is more general than plain DES/3DES, but no implementation details are visible in the provided subset.
