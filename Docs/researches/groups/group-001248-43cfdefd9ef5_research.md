## `sources/bpf-next/drivers/crypto/omap-aes.h`
- Purpose: shared register map, flags, context structs, and cross-file function declarations for the OMAP AES/GCM driver family.
- Important symbols: register offset macros like `AES_REG_KEY/IV/CTRL/DATA_N/TAG_N`, control bits for CBC/CTR/GCM and counter width, request mode flags `FLAGS_*`, and queue/cache sizing constants.
- Core structs: `omap_aes_ctx` stores key/nonce/fallback skcipher; `omap_aes_gcm_ctx` adds expanded AES key; `omap_aes_reqctx` carries per-request IV/auth tag/fallback request; `omap_aes_pdata` abstracts SoC-specific offsets and trigger callback; `omap_aes_dev` is the runtime device state with engine, DMA, SG bookkeeping, and AEAD/skcipher request pointers.
- Dependencies/integration: depends on Linux crypto engine, skcipher/aead APIs, DMA, scatterlists, completions, and platform data supplied by implementation files.
- Risks/study notes: many semantics are encoded in bitfields and flag shifts, so cleanup/copy state must match `FLAGS_*_ST_SHIFT`; `fallback_req` is intentionally last in `omap_aes_reqctx`, implying reqsize/layout assumptions elsewhere.

## `sources/bpf-next/drivers/crypto/omap-crypto.c`
- Purpose: common SG alignment/copy helpers used by OMAP crypto drivers when hardware/DMA alignment constraints are not met.
- Important routines: `omap_crypto_align_sg()` decides between direct use, page-backed buffer copy (`omap_crypto_copy_sgs()`), or SG list cloning (`omap_crypto_copy_sg_lists()`); `omap_crypto_cleanup()` copies data back if needed and frees allocated pages/SGs.
- Dependencies: Linux scatterlist/scatterwalk APIs, page allocators, `sg_nents_for_len`, and caller-owned device flags for tracking copied state.
- Integration role: shared utility layer for OMAP DES/AES-style drivers to normalize SGs before DMA/PIO and unwind after completion.
- Risks/study notes: `bs` is unused in `omap_crypto_copy_sg_lists()` except as interface symmetry; cleanup correctness depends on caller passing the same `flags_shift` and original length; page allocation is `GFP_ATOMIC`, so fallback pressure is possible under load.

## `sources/bpf-next/drivers/crypto/omap-crypto.h`
- Purpose: public interface and flag definitions for the OMAP crypto SG-alignment helper library.
- Important symbols: status codes `OMAP_CRYPTO_NOT_ALIGNED` / `OMAP_CRYPTO_BAD_DATA_LENGTH`, runtime flags `OMAP_CRYPTO_DATA_COPIED` / `OMAP_CRYPTO_SG_COPIED`, and request options such as `OMAP_CRYPTO_FORCE_COPY`, `OMAP_CRYPTO_ZERO_BUF`, `OMAP_CRYPTO_FORCE_SINGLE_ENTRY`.
- Dependencies/integration: included by device drivers like OMAP DES; exposes only `omap_crypto_align_sg()` and `omap_crypto_cleanup()`.
- Risks/study notes: header is thin, but flag bit meanings are part of the ABI between helper and drivers, especially the caller-chosen `flags_shift`.

## `sources/bpf-next/drivers/crypto/omap-des.c`
- Purpose: complete OMAP DES/3DES platform driver with crypto-engine integration, DMA/PIO data path, runtime PM, and algorithm registration.
- Important symbols/configuration: register macros for key/IV/control/DMA/IRQ, mode flags `FLAGS_ENCRYPT/CBC/INIT/BUSY`, `omap_des_pdata` tables for OMAP4 offsets, and four registered skcipher algorithms (`ecb/cbc` for DES and 3DES).
- Main flow: request enters via `omap_des_crypt()`, is queued to crypto engine, prepared by `omap_des_prepare_req()` using `omap_crypto_align_sg()`, hardware configured in `omap_des_write_ctrl()`, then processed via DMA (`omap_des_crypt_dma_start`) or IRQ-driven PIO fallback.
- Dependencies: crypto engine/skcipher API, DMAengine, platform/of probing, PM runtime, shared OMAP SG helper.
- Integration role: hardware-backed skcipher provider for OMAP DES blocks; SoC-specific behavior is isolated through `omap_des_pdata` and DT match data.
- Risks/study notes: probe falls back to PIO only if DMA setup fails and IRQ registers are defined; done path calls `dma_sync_sg_for_device()` on output before unmap, which is unusual enough to scrutinize; `BUG_ON()` in IRQ path turns malformed SG state into fatal kernel failure.

## `sources/bpf-next/drivers/crypto/omap-sham.c`
- Purpose: large OMAP SHA/MD5/HMAC driver supporting OMAP2/4/5 variants, DMA or CPU feed paths, partial-state import/export, and crypto-engine request handling.
- Important symbols/configuration: extensive register/mode definitions, device/context flags (`FLAGS_FINAL`, `FLAGS_DMA_ACTIVE`, `FLAGS_HMAC`, mode bits shifted by `FLAGS_MODE_SHIFT`), per-SoC `omap_sham_pdata` function tables, and algorithm arrays for SHA1/MD5, SHA224/256, SHA384/512 plus HMAC forms.
- Main flow: `omap_sham_init()` selects algorithm mode and HMAC setup, `omap_sham_prepare_request()` stages buffered bytes and aligned SGs, `omap_sham_update_req()` chooses CPU vs DMA, interrupts/workqueue drive completion, and `omap_sham_finish_req()` either re-enqueues huge requests or finalizes digest/HMAC.
- Dependencies: crypto engine ahash API, shash fallback providers, DMAengine, PM runtime, DT/IRQ/resource handling, sysfs attributes for `fallback` and `queue_len`.
- Integration role: asynchronous ahash provider with software fallback for small/final/HMAC-limited cases and variant-specific register programming through pdata callbacks.
- Risks/study notes: very stateful code path with many flag transitions; huge-request handling re-enqueues the same request and must preserve digest state correctly; HMAC behavior differs based on `FLAGS_AUTO_XOR`, so SoC capability materially changes software/hardware division.

## `sources/bpf-next/drivers/crypto/padlock-aes.c`
- Purpose: x86 VIA PadLock AES driver implementing base cipher plus `ecb(aes)` and `cbc(aes)` skcipher algorithms using PadLock instructions.
- Important symbols: `struct cword` control word packed/aligned for hardware, `struct aes_ctx` with aligned expanded keys and encrypt/decrypt cwords, CPU-local `paes_last_cword` cache, and low-level asm helpers `rep_xcrypt_ecb/cbc`.
- Main flow: `aes_set_key()` prepares control words and expanded keys, optionally using software `aes_expandkey()` when hardware extended-key generation is unavailable; encrypt/decrypt entry points use walk helpers and PadLock instructions, with page-boundary copy workarounds for instruction prefetch behavior.
- Dependencies: x86 CPU feature detection, PadLock instruction encoding, crypto cipher/skcipher APIs, per-CPU state.
- Integration role: registers generic `"aes"` plus skcipher ECB/CBC implementations when `X86_FEATURE_XCRYPT` and `X86_FEATURE_XCRYPT_EN` are present.
- Risks/study notes: correctness depends on strict alignment/layout comments in `aes_ctx`; control-word cache invalidation across CPUs is manual; several decrypt paths store `&ctx->cword.encrypt` back into `paes_last_cword`, which is intentional-looking but worth checking when studying key-reset semantics.

## `sources/bpf-next/drivers/crypto/padlock-sha.c`
- Purpose: VIA PadLock SHA1/SHA256 shash driver, with fallback-backed block updates for general CPUs and direct multi-block hardware update variants for VIA Nano.
- Important symbols: `PADLOCK_SHA_DESCSIZE`, `padlock_shash_desc_ctx()` alignment helper, generic update path `padlock_sha_update()`, hardware finup asm for SHA1/SHA256, and Nano-specific update implementations.
- Dependencies: x86 CPU feature checks (`X86_FEATURE_PHE`, `PHE_EN`), fallback `crypto_ahash`, shash import/export state handling, PadLock instruction encodings.
- Integration role: registers either fallback-assisted shash algorithms or Nano-specific multi-part variants depending on CPU model; explicitly refuses newer family `0x07+` CPUs due to self-test failures.
- Risks/study notes: `update()` returns remaining tail bytes rather than `0`, matching block-only shash conventions but easy to misread; import masks the last state word to avoid faulting on malformed state; fallback `init_tfm` enforces matching state sizes between shash and ahash providers.

## `sources/bpf-next/drivers/crypto/qce/Makefile`
- Purpose: build composition for Qualcomm Crypto Engine driver objects.
- Important configuration: always builds `core.o`, `common.o`, and `dma.o` into `qcrypto.o`; conditionally adds `sha.o`, `skcipher.o`, and `aead.o` under their respective Kconfig symbols.
- Integration role: reflects the modular split between transport/core logic and algorithm-specific frontends.
- Risks/study notes: feature coverage in the final module is Kconfig-driven; source readers should map missing runtime behavior to these compile-time switches first.

## `sources/bpf-next/drivers/crypto/qce/aead.c`
- Purpose: AEAD frontend for Qualcomm CE, covering authenc(HMAC+CBC) and AES-CCM/RFC4309 with DMA-backed async execution and software fallback.
- Important symbols/configuration: AEAD registration table `aead_def[]`; request/context handling in `qce_aead_reqctx`; CCM helpers for AAD formatting and nonce construction; completion path `qce_aead_done()` that appends or verifies tags.
- Main flow: `qce_aead_crypt()` sets flags and fallback policy, queued requests are handled by `qce_aead_async_req_handle()`, which prepares source/destination SG tables, maps DMA, starts BAM transfers, and kicks hardware through `qce_start()`.
- Dependencies: QCE core/common/dma layers, Linux AEAD API, GCM/authenc/CCM helpers, DES/AES key validators, scatterwalk SG helpers.
- Integration role: exposes CE-backed AEAD algorithms and bridges hardware limitations by diverting unsupported cases such as AES-192 CCM or duplicate 3DES subkeys to fallback.
- Risks/study notes: resource ownership differs significantly between CCM and non-CCM paths; `need_fallback` is stored in transform context, so request-time toggling must be reset carefully; decrypt tag verification for non-CCM is software `memcmp`, so timing behavior is not hardened here.

## `sources/bpf-next/drivers/crypto/qce/aead.h`
- Purpose: AEAD-specific context and request structures plus template accessor for QCE.
- Important symbols: `qce_aead_ctx` stores encryption/auth keys, RFC4309 salt, authsize, fallback pointer, and `need_fallback`; `qce_aead_reqctx` stores DMA SG state, CCM temporary buffers/nonces, and trailing `fallback_req`.
- Dependencies/integration: includes `common.h` and `core.h`; used by `aead.c` and hardware programming in `common.c`.
- Risks/study notes: `fallback_req` at struct end is layout-sensitive for reqsize calculations; `QCE_MAX_KEY_SIZE` is 64 bytes, enough for auth keys and AES-256 but shared across different AEAD families.

## `sources/bpf-next/drivers/crypto/qce/cipher.h`
- Purpose: shared skcipher context/request definitions for QCE block cipher implementations.
- Important symbols: `qce_cipher_ctx` with raw encryption key and fallback skcipher; `qce_cipher_reqctx` with flags, IV, SG tables, cryptlen, and trailing `fallback_req`.
- Dependencies/integration: used by `skcipher.c`, `common.c`, and core dispatch through `to_cipher_tmpl()`.
- Risks/study notes: comments document expected request layout; only encryption key material is stored, so hardware programming logic must derive mode-specific handling elsewhere.

## `sources/bpf-next/drivers/crypto/qce/common.c`
- Purpose: low-level QCE hardware programming layer for ahash, skcipher, and AEAD requests, plus status/version helpers.
- Important symbols: MMIO helpers `qce_read/write`, config register builder `qce_config_reg()`, auth/encryption config encoders `qce_auth_cfg()` and `qce_encr_cfg()`, per-type register setup routines, and `qce_check_status()`.
- Dependencies: `regs-v5.h` register definitions, per-algorithm request/context headers, compile-time feature gates for SHA/SKCIPHER/AEAD.
- Integration role: central bridge from generic crypto request contexts to CE v5 register programming; called via `qce_start()` from algorithm frontends.
- Risks/study notes: endian conversion is asymmetric across different paths and easy to get wrong; CCM programming is split between encryption and auth register blocks; XTS IV byte reversal in `qce_xts_swapiv()` is hardware-specific and critical to interoperability.

## `sources/bpf-next/drivers/crypto/qce/common.h`
- Purpose: common flags, size constants, and algorithm template definition shared across all QCE subdrivers.
- Important symbols: algorithm/mode bits `QCE_ALG_*`, `QCE_HASH_*`, `QCE_MODE_*`, direction bits `QCE_ENCRYPT/DECRYPT`, helper predicates `IS_*`, and `struct qce_alg_template` storing registration metadata and backpointer to `qce_device`.
- Dependencies/integration: included nearly everywhere in `qce/`; drives both software decisions and register encoding.
- Risks/study notes: `QCE_MODE_MASK` spans bits 8..12, so callers relying on exact mode equality must mask properly; `digest_size` in `qce_alg_template` is `const`, implying initialization only at allocation time.

## `sources/bpf-next/drivers/crypto/qce/core.c`
- Purpose: top-level Qualcomm CE platform driver and async request scheduler.
- Important symbols/configuration: queue length `QCE_QUEUE_LENGTH`, algorithm ops table `qce_ops[]`, request serialization in `qce_handle_queue()`, completion work `qce_req_done_work()`, and probe-time resource setup including clocks, interconnect bandwidth, DMA, and algorithm registration.
- Dependencies: QCE DMA/common/algorithm modules, crypto queue API, platform resources, clocks, ICC bandwidth API.
- Integration role: owns the single active hardware request, dispatches by crypto algorithm type, and exposes `async_req_enqueue` / `async_req_done` callbacks to per-algorithm frontends.
- Risks/study notes: rollback in `devm_qce_register_algs()` appears buggy because the inner cleanup loop calls `ops->unregister_algs(qce)` instead of `qce_ops[j]->unregister_algs(qce)`; queue depth is 1, so backlog behavior matters under concurrency.

## `sources/bpf-next/drivers/crypto/qce/core.h`
- Purpose: shared core device and algorithm-ops structure declarations for QCE.
- Important symbols: `struct qce_device` encapsulates queue/lock/work/current request, MMIO base, clocks, ICC path, DMA data, burst sizing, and algorithm callbacks; `struct qce_algo_ops` defines registration/unregistration/request-dispatch hooks per crypto type.
- Dependencies/integration: forms the contract between `core.c` and algorithm modules.
- Risks/study notes: request completion is centralized in `qce_req_done_work`, so algorithm modules must only set `qce->result` and call `async_req_done`.

## `sources/bpf-next/drivers/crypto/qce/dma.c`
- Purpose: DMA channel acquisition, release, SG descriptor preparation, and helper SG-table copying for QCE.
- Important routines: `devm_qce_dma_request()`, `qce_sgtable_add()`, `qce_dma_prep_sgs()`, `qce_dma_issue_pending()`, `qce_dma_terminate_all()`.
- Dependencies: DMAengine, SG APIs, result buffer layout from `dma.h`.
- Integration role: shared transport layer used by ahash/skcipher/aead frontends and cleaned up via devm action.
- Risks/study notes: `qce_sgtable_add()` copies SG metadata into preallocated slots rather than chaining originals, so callers must size tables correctly; result buffer is allocated as one block with trailing ignore buffer.

## `sources/bpf-next/drivers/crypto/qce/dma.h`
- Purpose: DMA-related constants, result-dump ABI, and function declarations for QCE.
- Important symbols: `QCE_BAM_BURST_SIZE`, `struct qce_result_dump` register dump layout, `QCE_RESULT_BUF_SZ`, and `struct qce_dma_data` holding rx/tx channels plus shared result/ignore buffers.
- Dependencies/integration: shared by `core.c`, algorithm modules, and `common.c`.
- Risks/study notes: result-dump struct is part of the hardware/software contract; field order matters because frontends read IVs, auth counts, and status directly from DMA memory.

## `sources/bpf-next/drivers/crypto/qce/regs-v5.h`
- Purpose: complete CE v5 register and bitfield definition header.
- Important symbols: MMIO offsets for version/status/config, encryption/auth segments, IV/key regions, and result fields; bit encodings for config, auth mode/size/position, encryption mode/key size, and status error conditions.
- Dependencies/integration: consumed by `common.c` for all hardware programming and status decoding.
- Risks/study notes: auth mode enums overlap numerically between SHA/HMAC and CCM/CMAC contexts, so callers must pair them with correct `AUTH_ALG`; understanding CE behavior requires this file alongside the programming sequences in `common.c`.

## `sources/bpf-next/drivers/crypto/qce/sha.c`
- Purpose: QCE ahash/HMAC frontend for SHA1 and SHA256 with DMA offload, buffered update/final handling, state import/export, and HMAC key preprocessing.
- Important symbols/configuration: `qce_sha_saved_state`, algorithm table `ahash_def[]`, standard IV arrays, update/final pipeline in `qce_ahash_update()` / `qce_ahash_final()`, and HMAC key hashing in `qce_ahash_hmac_setkey()`.
- Main flow: `qce_ahash_init()` seeds digest/flags, updates buffer partial blocks and enqueue full blocks, completion copies digest and byte counts from result dump, and final zero-length cases use known constant hashes.
- Dependencies: QCE core/dma/common layers, Linux ahash API, scatterwalk, zero-message hash constants.
- Integration role: async hash provider registered per QCE device; request state is preserved across update/final and import/export.
- Risks/study notes: `qce_ahash_update()` uses `sg_dma_len()` while walking SGs before DMA mapping in this file’s local logic, which is suspicious because DMA lengths are typically not valid until mapping; exact semantics merit close review.

## `sources/bpf-next/drivers/crypto/qce/sha.h`
- Purpose: context and request-state declarations for QCE SHA/HMAC support.
- Important symbols: `qce_sha_ctx` stores padded HMAC auth key; `qce_sha_reqctx` stores partial buffer, digest, byte counts, original request pointers, state flags, temporary SG chain, auth key pointer, and result SG.
- Dependencies/integration: used by `sha.c`, `common.c`, and core dispatch.
- Risks/study notes: request context mixes persistent hash state and per-submission DMA metadata, so callers must reinitialize carefully; `to_ahash_tmpl()` reconstructs the template from crypto API internals rather than direct backpointer storage.

## `sources/bpf-next/drivers/crypto/qce/skcipher.c`
- Purpose: QCE skcipher frontend for AES, DES, and 3DES modes with DMA offload and selective software fallback.
- Important symbols/configuration: module parameter `aes_sw_max_len`, algorithm definition table `skcipher_def[]`, request completion `qce_skcipher_done()`, and fallback-aware setkey/crypt routines.
- Main flow: `qce_skcipher_crypt()` validates length/mode, decides between hardware and fallback for unsupported AES-192/XTS cases, and enqueues hardware requests; async handler builds dst SG plus result dump buffer, maps DMA, and launches CE.
- Dependencies: QCE cipher/common/core layers, DMA, crypto skcipher/des helpers.
- Integration role: registers eight block-cipher modes and adapts hardware restrictions to crypto API behavior.
- Risks/study notes: identical XTS halves and some 3DES repeated-key cases return `-ENOKEY` rather than automatically falling back; `aes_sw_max_len` warns that values `<16` break AES-GCM, showing cross-algorithm coupling through shared hardware thresholds.

## `sources/bpf-next/drivers/crypto/qcom-rng.c`
- Purpose: Qualcomm PRNG/TRNG platform driver exposing both crypto RNG and optional hwrng interfaces.
- Important symbols/configuration: PRNG register offsets/masks, `qcom_rng_match_data` feature knobs (`skip_init`, `hwrng_support`), `qcom_rng_read()` polling loop, and algorithm registration `qcom_rng_alg`.
- Dependencies: crypto RNG API, hwrng framework, clocks, OF/ACPI match data, MMIO polling.
- Integration role: probe registers a single global `qcom_rng_dev` used by transform init; specific compatibles decide whether hardware needs initialization and whether `/dev/hwrng` support is exposed.
- Risks/study notes: global singleton `qcom_rng_dev` means multiple devices are not modeled independently; `qcom_rng_read()` treats a zero data word as `-EINVAL`, which is a policy decision visible in entropy delivery.

## `sources/bpf-next/drivers/crypto/rockchip/Makefile`
- Purpose: build composition for the Rockchip crypto driver.
- Important configuration: always links `rk3288_crypto.o`, `rk3288_crypto_skcipher.o`, and `rk3288_crypto_ahash.o` into `rk_crypto.o`.
- Integration role: indicates the Rockchip driver is split into shared probe/core plus separate skcipher and ahash implementations.
- Risks/study notes: no conditional subfeatures here; all listed pieces build whenever `CONFIG_CRYPTO_DEV_ROCKCHIP` is enabled.

## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto.c`
- Purpose: Rockchip crypto engine platform/core driver handling clocks, reset, PM, IRQ, engine creation, algorithm registration, and debugfs stats.
- Important symbols/configuration: global `rocklist` device list, SoC variant tables (`rk3288_variant`, `rk3328_variant`, `rk3399_variant`), PM autosuspend, IRQ handler `rk_crypto_irq_handle()`, and shared algorithm list `rk_cipher_algs[]`.
- Dependencies: crypto engine, runtime PM, reset/clock frameworks, debugfs, OF match data, the algorithm descriptors defined in companion files.
- Integration role: first probed device registers all algorithms globally and debugfs; additional devices join the rotation list used by `get_rk_crypto()`.
- Risks/study notes: error unwind in `rk_crypto_register()` uses `rk_cipher_algs[i]` instead of `rk_cipher_algs[k]` in one branch, which looks incorrect; only the first device triggers global algorithm registration, so multi-device behavior depends on list rotation rather than per-device algorithm instances.

## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto.h`
- Purpose: Rockchip crypto register definitions, core structs, statistics container, and cross-file externs.
- Important symbols: register maps for interrupt/control/config, AES/TDES/HASH blocks; helper macros `CRYPTO_READ/WRITE`; runtime structs `rk_crypto_info`, `rk_cipher_ctx/rctx`, `rk_ahash_ctx/rctx`, and `rk_crypto_tmp`.
- Dependencies/integration: shared by Rockchip core, skcipher, and ahash files; `rk_crypto_tmp` wraps either skcipher or ahash engine algorithms plus per-algorithm statistics.
- Risks/study notes: comments note `fallback_req` must remain at the end of `rk_cipher_rctx`; stats fields distinguish several fallback reasons, which helps interpret driver behavior during study.

## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto_ahash.c`
- Purpose: Rockchip ahash implementation for SHA1/SHA256/MD5, using hardware only for digest-style requests and software fallback for incremental or misaligned cases.
- Important symbols/configuration: fallback decision `rk_ahash_need_fallback()`, zero-message special-case handling, register initialization `rk_ahash_reg_init()`, engine run function `rk_hash_run()`, and algorithm descriptors `rk_ahash_sha1/sha256/md5`.
- Main flow: direct `digest()` requests either fallback immediately, return known zero-message digests, or enqueue to the engine; update/final/finup/import/export all delegate to fallback ahash transforms.
- Dependencies: Rockchip core header, crypto engine ahash API, runtime PM, DMA mapping, zero-message digest constants.
- Integration role: exposes hardware digest acceleration while leaving streaming hash semantics entirely to fallback software.
- Risks/study notes: hardware path appears digest-only despite registering full ahash methods; `rk_hash_run()` waits on DMA completion with a fixed 2s timeout and then polls hash status, so long or wedged transfers can stall the engine path.
