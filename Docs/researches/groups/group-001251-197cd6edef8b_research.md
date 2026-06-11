## `sources/bpf-next/drivers/crypto/talitos.c`
- Purpose: full Freescale/NXP SEC “talitos” platform driver. It owns device/channel reset, IRQ/tasklet completion, DMA descriptor submission, RNG registration, and Linux crypto API registration for AEAD, skcipher, and ahash/HMAC.
- Important symbols:
  - Descriptor/DMA helpers: `to_talitos_ptr*()`, `map_single_talitos_ptr*()`, `talitos_sg_map*()`, `talitos_edesc_alloc()`.
  - Queueing/completion: `talitos_submit()`, `flush_channel()`, `get_request_hdr()`, `current_desc_hdr()`.
  - HW lifecycle: `reset_channel()`, `reset_device()`, `init_device()`, `talitos_probe()`, `talitos_remove()`.
  - Error/IRQ paths: `talitos_error()`, `DEF_TALITOS{1,2}_INTERRUPT`, `DEF_TALITOS{1,2}_DONE`.
  - Crypto entrypoints: `aead_*`, `skcipher_*`, `ahash_*`, plus `driver_algs[]` descriptor-template table.
- Dependencies and configuration: heavily tied to Linux DMA, scatterlist, tasklets/workqueues, platform/of APIs, hwrng, and the crypto subsystem. Behavior splits on SEC generation via `has_ftr_sec1()` and feature bits derived from DT compatibles/properties.
- Integration role: this is the main “glue” layer between kernel crypto requests and talitos descriptor hardware. `driver_algs[]` encodes which Linux algorithm names map to which descriptor type / execution units; `hw_supports()` filters those registrations against DT-advertised capabilities.
- Risks visible here:
  - DMA mapping calls generally do not check mapping failure paths.
  - A large amount of SEC1/SEC2 bifurcation exists in hot paths; descriptor layout/link-table mistakes would be hard to validate.
  - Error recovery is complex: some cases continue channels, others reset channel/device and purge queues. That makes correctness sensitive to subtle ISR/status interpretation.
  - Async hash state is intricate on SEC1, especially split-request handling and the zero-length-message workaround in `talitos_handle_buggy_hash()`.
- Study notes: read in layers: `talitos_probe()`/feature setup first, then request submission/completion, then one family at a time (`ipsec_esp`, `common_nonsnoop`, `common_nonsnoop_hash`). `driver_algs[]` is the best index for supported modes and descriptor header composition.

## `sources/bpf-next/drivers/crypto/talitos.h`
- Purpose: hardware contract header for talitos. It defines descriptor formats, register offsets, bitfields, per-channel/per-device software state, and feature gating.
- Important symbols:
  - Core structs: `struct talitos_ptr`, `struct talitos_desc`, `struct talitos_edesc`, `struct talitos_request`, `struct talitos_channel`, `struct talitos_private`.
  - Feature split: `has_ftr_sec1()`, `TALITOS_FTR_*`.
  - Descriptor decoding/macros: `DESC_TYPE()`, `PRIMARY_EU()`, `SECONDARY_EU()`, `DESC_HDR_*`, `DESC_PTR_*`.
  - Register map: `TALITOS_*` offsets for MCR/IMR/ISR/channel regs/EU regs.
- Dependencies: assumes Linux endian helpers, DMA address handling, platform/device abstractions, tasklets, hwrng, and config symbols `CONFIG_CRYPTO_DEV_TALITOS1/2`.
- Integration role: shared ABI between driver logic and hardware. `talitos.c` builds descriptors directly from these layouts/macros; mistakes here would corrupt wire format.
- Risks/study notes:
  - `struct talitos_ptr` overlays SEC1 and SEC2 formats via a union; all callers must branch consistently on `has_ftr_sec1()`.
  - `TALITOS_DESC_SIZE` intentionally excludes `next_desc`; SEC1 chained-hash logic depends on that nuance.
  - Good first-pass anchors are `struct talitos_desc` and the `DESC_HDR_*` macros, because most of `talitos.c` is descriptor assembly around them.

## `sources/bpf-next/drivers/crypto/tegra/Makefile`
- Purpose: build manifest for the Tegra Security Engine driver.
- Important configuration:
  - Aggregates `tegra-se-key.o` and `tegra-se-main.o` into `tegra-se-objs`.
  - Adds algorithm modules through `tegra-se-y += tegra-se-aes.o` and `tegra-se-y += tegra-se-hash.o`.
  - Final object is gated by `CONFIG_CRYPTO_DEV_TEGRA`.
- Integration role: indicates a single composite driver split into transport/core (`main`), keyslot management, AES/AEAD/CMAC algorithms, and hash/HMAC algorithms.
- Study note: file split mirrors runtime responsibilities cleanly; use it as the map for reading order.

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-aes.c`
- Purpose: NVIDIA Tegra SE AES-side algorithm implementation. It registers skcipher (`cbc/ecb/ctr/xts`), AEAD (`gcm/ccm`), and ahash-style `cmac(aes)` handlers on top of `crypto_engine` and host1x command submission.
- Important symbols:
  - Contexts: `tegra_aes_ctx`, `tegra_aead_ctx`, `tegra_cmac_ctx` and matching request contexts.
  - HW config builders: `tegra234_aes_crypto_cfg()`, `tegra234_aes_cfg()`, `tegra_aes_prep_cmd()`, `tegra_gmac_prep_cmd()`, `tegra_gcm_*_prep_cmd()`, `tegra_cbcmac_prep_cmd()`, `tegra_ctr_prep_cmd()`.
  - Request executors: `tegra_aes_do_one_req()`, `tegra_gcm_do_one_req()`, `tegra_ccm_do_one_req()`, `tegra_cmac_do_one_req()`.
  - Registration tables: `tegra_aes_algs[]`, `tegra_aead_algs[]`, `tegra_cmac_algs[]`.
- Dependencies: Linux crypto engine, scatterwalk, DMA coherent buffers, host1x submission via `tegra_se_host1x_submit()`, and keyslot helpers from `tegra-se-key.c`.
- Integration role: converts crypto API requests into staged SE command streams. GCM/CCM are explicitly decomposed into multiple hardware operations rather than single monolithic descriptors.
- Risks visible here:
  - `tegra_aes_do_one_req()` updates IV and copies output even if `tegra_se_host1x_submit()` fails; no `ret` check guards postprocessing.
  - `tegra_ccm_do_one_req()` has an apparent uninitialized `ret` path when `inbuf` allocation fails and jumps to `out_finalize`.
  - `tegra_ccm_do_one_req()` frees `outbuf` using `inbuf.size` and `inbuf` using `outbuf.size`; sizes happen to match in current allocation logic, but cleanup is semantically swapped.
  - `tegra_cmac_export()` / `tegra_cmac_import()` memcpy the whole request context, including live buffer pointers/DMA addresses, which is fragile as serialized state.
- Study notes:
  - `se_algname_to_algid()` in the header explains how algorithm names map to the `SE_ALG_*` enum used here.
  - CCM is implemented as CBC-MAC + CTR, not via a dedicated CCM hardware mode.
  - GCM is split into optional GMAC over AAD, encrypt/decrypt over payload, then FINAL/tag generation or verification.

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-hash.c`
- Purpose: Tegra SE hash/HMAC driver for SHA1/SHA2/SHA3 and selected HMAC variants, built on the same `crypto_engine`/host1x backend.
- Important symbols:
  - Contexts: `tegra_sha_ctx`, `tegra_sha_reqctx`.
  - Config/command logic: `tegra_sha_get_config()`, `tegra_se_insert_hash_result()`, `tegra_sha_prep_cmd()`.
  - Execution stages: `tegra_sha_do_init()`, `tegra_sha_do_update()`, `tegra_sha_do_final()`, `tegra_sha_do_one_req()`.
  - Fallback layer: `tegra_sha_fallback_*()` and `tegra_sha_init_fallback()`.
  - Registration table: `tegra_hash_algs[]`.
- Dependencies: scatterwalk, DMA coherent buffers, `crypto_engine`, `crypto_ahash` fallback objects, and keyslot management for HMAC.
- Integration role: provides async hash algorithms while preserving incremental state across update/final by storing intermediate results in `intr_res` and replaying them into HW registers.
- Risks visible here:
  - HMAC hardware enablement is effectively restricted by `aes_check_keylen()` in `tegra_hmac_setkey()`: non-128/192/256-bit HMAC keys always fall back, regardless of algorithm block size.
  - `tegra_sha_export()` / `tegra_sha_import()` memcpy raw request context, including DMA buffer pointers/addresses; that is much less robust than talitos’ explicit logical export state.
  - The fallback/non-fallback split is mixed across engine and direct crypto calls; tracing which path uses engine scheduling versus immediate fallback calls is important during debugging.
- Study notes:
  - `tegra_se_insert_hash_result()` is the key hardware-specific quirk handler, especially for SHA-384/512 register word ordering.
  - The driver keeps one residue block and processes only complete blocks during update, then finalizes with the remaining bytes.

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-key.c`
- Purpose: shared Tegra SE keyslot allocator/inserter/invalidator.
- Important symbols:
  - Global slot state: `tegra_se_keyslots`, `SE_KEY_RSVD_MASK`, `SE_KEY_VALID_MASK`, guarded by `kslt_lock`.
  - Core helpers: `tegra_keyslot_alloc()`, `tegra_keyslot_free()`, `tegra_key_insert()`, `tegra_key_submit()`, `tegra_key_submit_reserved()`, `tegra_key_invalidate*()`.
  - Command builder: `tegra_key_prep_ins_cmd()`.
- Dependencies: host1x command submission, the manifest callback in `struct tegra_se`, and AES-sized zero buffers for invalidation overwrite.
- Integration role: centralizes keyslot programming for both AES-family and HMAC-family drivers; request paths fall back to reserved slots when persistent slot allocation fails.
- Risks visible here:
  - Keyslot bookkeeping is global static state, not per-device; if multiple SE instances exist, this couples their slot allocation.
  - `tegra_key_invalidate_reserved()` overwrites but does not free reserved slots by design; callers must distinguish reserved vs allocated slots correctly.
  - `tegra_key_submit()` reuses an existing nonzero `keyid` if it still appears allocated; stale ownership assumptions would silently overwrite a slot.
- Study notes: the manifest callback is the policy hook: AES-side and hash-side drivers install different `se->manifest` implementations before using this helper layer.

## `sources/bpf-next/drivers/crypto/tegra/tegra-se-main.c`
- Purpose: Tegra SE core transport/runtime driver. It binds platform + host1x pieces, owns command buffer BOs, submits host1x jobs, starts the crypto engine, and selects the AES or hash algorithm set from DT match data.
- Important symbols:
  - BO lifecycle: `tegra_se_cmdbuf_*()`, `tegra_se_host1x_bo_alloc()`.
  - Submission path: `tegra_se_host1x_submit()`.
  - Client lifecycle: `tegra_se_client_init()`, `tegra_se_client_deinit()`, `tegra_se_host1x_register()`.
  - Platform lifecycle: `tegra_se_probe()`, `tegra_se_remove()`.
  - HW descriptors: `tegra234_aes_hw`, `tegra234_hash_hw`, `tegra_se_of_match[]`.
- Dependencies: host1x client/channel/syncpt/job APIs, DMA mapping, crypto engine, clock enablement, IOMMU stream ID retrieval, and per-algorithm init/deinit callbacks from the other Tegra files.
- Integration role: this is the only place that knows how to translate an SE command buffer into a host1x job and how to instantiate the AES-vs-hash device personalities.
- Risks visible here:
  - `tegra_se_host1x_submit()` returns directly on syncpoint wait timeout without the normal `host1x_job_unpin()` / `host1x_job_put()` cleanup path.
  - `tegra_se_client_deinit()` drops `cmdbuf` but not `keybuf`, which looks like a lifetime leak.
  - `tegra_se_host1x_bo_alloc()` leaks the wrapper struct if `dma_alloc_attrs()` fails.
- Study notes:
  - `tegra_se_hw` is the pivot abstraction: register layout, host1x class, and algorithm init/deinit are all selected from DT match data.
  - The command buffers are generic host1x BOs wrapping coherent DMA memory, not ad hoc MMIO writes.

## `sources/bpf-next/drivers/crypto/tegra/tegra-se.h`
- Purpose: shared Tegra SE register definitions, command-field macros, enums, core structs, and small helpers.
- Important symbols:
  - Register/bitfield macros for SHA and AES engines: `SE_SHA_*`, `SE_AES_*`, `SE_CFG_*`, `SE_CRYPTO_CFG_*`, `SE_LAST_BLOCK_*`.
  - Core runtime structs: `tegra_se`, `tegra_se_hw`, `tegra_se_regs`, `tegra_se_cmdbuf`, `tegra_se_datbuf`, `tegra_se_alg`.
  - Algorithm mapping helper: `se_algname_to_algid()`.
  - Host1x command encoders: `host1x_opcode_*()` and `se_host1x_opcode_*()` wrappers.
  - Reserved keyslot helpers: `tegra_key_submit_reserved_aes()`, `tegra_key_submit_reserved_xts()`, `tegra_key_is_reserved()`.
- Dependencies: host1x, IOMMU, crypto types, and Linux bitfield helpers.
- Integration role: acts as the ABI between Tegra algorithm files and the transport/key-management layers. Most host1x command streams are assembled from these macros directly.
- Risks/study notes:
  - `se_algname_to_algid()` maps `"ccm(aes)"` to `SE_ALG_CBC_MAC`; the actual CCM implementation is layered in C, not a dedicated enum.
  - `SE_CRYPTO_CFG_XTS_DECRYPT` is defined twice identically.
  - The `manifest` callback signature includes `user`, but current call sites always use `se->owner` set at probe.

## `sources/bpf-next/drivers/crypto/ti/Kconfig`
- Purpose: Kconfig entry for TI DTHE V2 crypto engine support.
- Important configuration:
  - Symbol: `CRYPTO_DEV_TI_DTHEV2`.
  - Depends on `ARCH_K3 || COMPILE_TEST`.
  - Selects `CRYPTO_ENGINE`, skcipher modes (`ECB/CBC/CTR/XTS`), AEAD modes (`GCM/CCM`), and `SG_SPLIT`.
- Integration role: declares the TI driver as an async crypto-engine-backed hardware offload path on TI K3 SoCs.
- Study note: selected algorithms line up with the TI Makefile, which currently only builds common and AES objects in this subset.

## `sources/bpf-next/drivers/crypto/ti/Makefile`
- Purpose: build rules for the TI DTHE V2 driver subset.
- Important configuration:
  - Produces `dthev2.o` when `CONFIG_CRYPTO_DEV_TI_DTHEV2` is enabled.
  - Current object list is `dthev2-common.o dthev2-aes.o`.
- Integration role: confirms that, in the visible subset, TI support is presently organized around common infrastructure plus AES-focused implementation.
- Study note: pairing with Kconfig suggests AEAD/skcipher support is expected from `dthev2-aes.o`; no hash object is visible in this subset.
