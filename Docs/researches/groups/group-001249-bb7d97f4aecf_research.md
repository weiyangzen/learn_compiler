## `sources/bpf-next/drivers/crypto/rockchip/rk3288_crypto_skcipher.c`
- Purpose: RK3288 symmetric cipher frontend for Linux crypto `skcipher`, exposing AES/DES/3DES ECB/CBC variants and routing eligible requests to the Rockchip engine.
- Important symbols: `rk_cipher_need_fallback()` enforces HW constraints on `cryptlen`, SG alignment, and equal src/dst chunking; `rk_cipher_run()` is the engine worker that does PM resume, DMA mapping, per-SG IV chaining, timeout handling, and request finalization; `rk_cipher_tfm_init()/exit()` allocate and free the software fallback tfm.
- Configuration/registration: six `struct rk_crypto_tmp` instances register `ecb/cbc(aes|des|des3_ede)` with `CRYPTO_ALG_ASYNC | CRYPTO_ALG_NEED_FALLBACK`, driver priorities 300, and per-algorithm align masks (`0x0f` for AES, `0x07` for DES).
- Dependencies: Linux crypto engine, scatterwalk helpers, DMA mapping, runtime PM, and Rockchip register/mode definitions from `rk3288_crypto.h` plus `get_rk_crypto()`.
- Integration role: request wrappers only set `rctx->mode`; all heavy lifting is centralized in `rk_cipher_run()` and `rk_cipher_hw_init()`, so this file is the skcipher-facing half of a larger RK3288 crypto driver.
- Risks: `rk_cipher_need_fallback()` only checks SG offsets/segment lengths, so behavior depends on external guarantees for DMA-safe buffers; timeout path returns `-EFAULT` after waiting but does not show explicit HW reset here; IV handling is subtle and split across encrypt/decrypt paths and per-segment backup buffers.
- Study notes: the main design pattern is “strict admission to HW, otherwise synchronous software fallback”; counters in `rk_crypto_tmp` (`stat_fb_*`, `stat_req`) are the main observability points visible here.

## `sources/bpf-next/drivers/crypto/s5p-sss.c`
- Purpose: Samsung S5PV210/Exynos Security SubSystem driver implementing AES skcipher offload plus optional SHA1/MD5/SHA256 ahash offload.
- Important symbols: `struct s5p_aes_dev` is the central device state for both AES and hash; `s5p_aes_interrupt()` advances DMA scatterlists and triggers tasklets; `s5p_hash_handle_queue()` and `s5p_hash_tasklet_cb()` implement the async hash queue/state machine; `s5p_aes_crypt_start()` programs AES registers and starts DMA.
- Configuration/platform data: `samsung_aes_variant` supplies AES/HASH register offsets and clock names; OF matches three compatibles with different offsets; `pdata->use_hash` is conditionally enabled and can be disabled if the expanded resource mapping fails.
- Dependencies: extensive use of kernel crypto API, DMA mapping, tasklets, spinlocks, OF/platform resources, clocks, and low-level register access macros for feed control, AES, and HASH blocks.
- Integration role: this is a full platform driver, not just an algorithm module. It probes hardware, registers `ecb/cbc/ctr(aes)` skciphers and `sha1/md5/sha256` ahashes, manages clocks/IRQs, and multiplexes one device-wide queue per function block.
- Risks: the driver is effectively singleton via global `s5p_dev`; async behavior is split between IRQ context and tasklets with several bitflag transitions, so race analysis matters; many unaligned/hash edge cases are handled by copying/allocating temporary SGs, which raises lifetime and cleanup sensitivity.
- Study notes: AES path prefers SG copies for alignment rather than software fallback, while hash path has a software fallback only for small/final-only workloads; good areas to trace are `s5p_hash_prepare_request()` for block buffering and `s5p_aes_interrupt()` for DMA progression semantics.

## `sources/bpf-next/drivers/crypto/sa2ul.c`
- Purpose: Texas Instruments K3 SA2UL driver providing skcipher, ahash, and AEAD acceleration through DMA descriptors, security contexts, and command labels.
- Important symbols: `struct sa_req` is the per-operation normalized request; `sa_run()` is the core DMA submission path; `sa_init_sc()` builds and swizzles hardware security contexts; `sa_format_cmdl_gen()` and `sa_update_cmdl()` create/update command labels; `sa_cipher_setkey()`, `sa_sha_setup()`, and `sa_aead_setkey()` build per-transform HW templates.
- Configuration/algorithm surface: `sa_algs[]` registers AES-CBC/ECB, 3DES-CBC/ECB, SHA1/SHA256/SHA512, and `authenc(hmac(sha1|sha256),cbc(aes))`; algorithm availability is gated by `match_data->supported_algos` from OF match entries.
- Dependencies: DMAengine with metadata, DMA pools for security contexts, crypto fallback tfms, SHA software implementations for HMAC ipad/opad preparation and AES inverse-key derivation, runtime PM, and TI SA register definitions from `sa2ul.h`.
- Integration role: this is the main platform driver and hardware abstraction layer. It owns probe/remove, engine enablement, DMA channel selection, child-device linking, algorithm registration, and the generic request submission path used by cipher/hash/AEAD frontends.
- Risks: heavy dependence on precise metadata layout and command label indices; size-based fallback is mandatory because SA2UL is documented here as unsafe for packet lengths 240..255 and limited to `U16_MAX`; request completion depends on DMA callbacks reading metadata back for IV/digest/tag extraction.
- Study notes: the file’s core abstraction is template-based offload. Transform setup precomputes security context + command label once, and each request mainly updates lengths/offsets/IVs before `sa_run()` submits DMA.

## `sources/bpf-next/drivers/crypto/sa2ul.h`
- Purpose: shared ABI/config header for SA2UL, defining register bits, engine IDs, context sizes, command-label layout, request context structures, and algorithm identifiers.
- Important symbols: `struct sa_crypto_data` holds device/DMA/context-ID allocation state; `struct sa_ctx_info` stores one security context plus command-label template; `struct sa_tfm_ctx` is the transform-private object used by skcipher/ahash/aead code; `struct sa_cmdl_upd_info` records where request-specific fields must be patched into a command label.
- Configuration constants: `SA_MAX_DATA_SZ` and `SA_UNSAFE_DATA_SZ_MIN/MAX` are critical runtime limits; `SA_MAX_NUM_CTX`, `SA_CTX_*_SZ`, and `SA_MAX_CMDL_WORDS` shape memory allocation and DMA metadata sizes.
- Dependencies: Linux crypto types, SHA/AES block constants, DMA/channel types, and platform-device infrastructure.
- Integration role: this header is effectively the contract between `sa2ul.c` and hardware-facing data structures. The driver relies on these offsets and enums to compose hardware-understood security contexts and PS data.
- Risks: duplicated `SA_CTX_ENC_*` offset defines appear twice; comments describe more capability than the visible `.c` currently uses, so some fields in `sa_cmdl_upd_info` and enums are dormant surface area; incorrect assumptions here would silently corrupt metadata rather than fail loudly.
- Study notes: when reading `sa2ul.c`, this header explains the otherwise opaque byte offsets, engine IDs, and command-label word budgets.

## `sources/bpf-next/drivers/crypto/sahara.c`
- Purpose: Freescale/NXP SAHARA accelerator driver for AES ECB/CBC and SHA1/SHA256 hashing using the crypto engine framework and hardware descriptor chains.
- Important symbols: `sahara_hw_desc` and `sahara_hw_link` model the HW descriptor/link DMA format; `sahara_hw_descriptor_create()` builds AES key/data descriptor chains; `sahara_sha_prepare_request()` buffers partial blocks across updates; `sahara_do_one_request()` dispatches either AES or hash through one engine worker.
- Configuration/registration: registers two AES skciphers and SHA1 always, SHA256 only on version > 3; OF matches `fsl,imx53-sahara` and `fsl,imx27-sahara`; probe validates hardware version from `SAHARA_REG_VERSION`.
- Dependencies: crypto engine, DMA mapping/coherent allocations, clocks, IRQs, SG helpers, and many SAHARA-specific register/header bit encodings defined locally.
- Integration role: full platform driver that allocates coherent descriptor/key/IV/context/link memory, starts a crypto engine, and exposes algorithms to the kernel crypto API.
- Risks: AES HW support is effectively limited to 128-bit keys; 192/256-bit keys force fallback; synchronous waiting on completion with fixed timeout dominates both AES and SHA paths; SHA state export/import is raw request-context memcpy, so structure layout stability matters.
- Study notes: descriptor construction is the main thing to understand here. AES uses one descriptor for key/IV setup and one for linked data buffers; SHA uses saved context chaining to support incremental hashing.

## `sources/bpf-next/drivers/crypto/starfive/Kconfig`
- Purpose: build-time enablement for the StarFive JH7110 crypto driver.
- Important configuration: `CRYPTO_DEV_JH7110` is tristate, depends on `SOC_STARFIVE && AMBA_PL08X` or `COMPILE_TEST`, and also on `HAS_DMA`.
- Selected dependencies: enables `CRYPTO_ENGINE` and a broad software stack of AES/CCM/GCM/ECB/CBC/CTR, HMAC, SHA256/SHA512/SM3, and RSA primitives, indicating the driver uses both offload and software fallback helpers.
- Integration role: this is the entry point that makes the StarFive driver family buildable as `jh7110-crypto`.
- Risks: the `select` list is broad; it pulls in fallback-capable primitives and may increase kernel feature surface even if only some algorithms are used at runtime.
- Study notes: useful for understanding why the StarFive sources freely allocate fallback tfms like `ecb(aes-lib)` and `gcm_base(...)`.

## `sources/bpf-next/drivers/crypto/starfive/Makefile`
- Purpose: object composition for the StarFive crypto module.
- Important configuration: when `CONFIG_CRYPTO_DEV_JH7110` is enabled, it builds `jh7110-crypto.o` from `jh7110-cryp.o`, `jh7110-hash.o`, `jh7110-rsa.o`, and `jh7110-aes.o`.
- Dependencies/integration: shows the driver is split into probe/core, hash, RSA, and AES units, all linked into one module.
- Risks: build failure in any listed sub-object breaks the single module; this file also confirms that some referenced functions in visible sources come from unseen `jh7110-hash.c` and `jh7110-rsa.c`.
- Study notes: useful map for repository navigation; `jh7110-cryp.o` is the orchestrator, while `jh7110-aes.o` is just one algorithm family.

## `sources/bpf-next/drivers/crypto/starfive/jh7110-aes.c`
- Purpose: StarFive JH7110 AES driver implementing ECB/CBC/CTR skcipher and GCM/CCM AEAD on top of a shared crypto device and DMA engine.
- Important symbols: `starfive_aes_hw_init()` resets/programs the AES core, writes key/IV/nonce/lengths, and starts CCM/GCM flows; `starfive_aes_map_sg()` walks SGs and submits one-segment DMA transfers; `starfive_aes_finish_req()` reads auth tags and final IV state and finalizes the crypto-engine request.
- Configuration/registration: three `skcipher_engine_alg` entries and two `aead_engine_alg` entries register `ecb/cbc/ctr(aes)` and `gcm/ccm(aes)` with priority 200 and `CRYPTO_ALG_NEED_FALLBACK`; fallback tfms are the generic `*-lib` implementations and `ccm_base`/`gcm_base`.
- Dependencies: `jh7110-cryp.h` for register layouts and shared device/request structs, crypto engine, GCM helpers, scatterwalk, DMAengine, and polling helpers.
- Integration role: algorithm-family implementation for the common StarFive platform driver. It depends on `starfive_cryp_find_dev()` to bind to a probed device and uses the shared `cryp->engine`.
- Risks: request code mutates `sg_dma_len()` temporarily during DMA submission; AEAD path explicitly falls back for all CCM decryption and for unaligned SG layouts; AAD handling copies associated data into a linear buffer and manually feeds registers, so large/odd AAD cases deserve scrutiny.
- Study notes: the driver prefers hardware for aligned data only; unlike some other drivers here, its fallback decision is per-request and includes AEAD-specific correctness constraints, not just unsupported key sizes.

## `sources/bpf-next/drivers/crypto/starfive/jh7110-cryp.c`
- Purpose: StarFive JH7110 crypto core/platform driver that probes hardware, manages clocks/reset/DMA, owns the crypto engine, and registers AES/hash/RSA algorithm families.
- Important symbols: `struct starfive_dev_list` and `starfive_cryp_find_dev()` provide a global device registry used by algorithm tfm init; `starfive_dma_init()` acquires `tx`/`rx` DMA channels; `starfive_cryp_probe()` wires resources together and registers algorithms.
- Configuration/runtime knobs: module parameter `side_chan` toggles AES side-channel mitigation and is copied into each device’s `side_chan` field.
- Dependencies: platform resources, clocks, reset controller, DMA channels, runtime crypto engine, and the separate `starfive_*_register_algs()` entry points.
- Integration role: central lifecycle manager for the StarFive driver family. Per-algorithm code does not probe hardware directly; it looks up a device from the global list populated here.
- Risks: clock enable and reset deassert calls are not checked for failure in the visible code; the device selection helper just picks the first device from the global list, so multi-device behavior is simplistic; algorithm registration unwind is manual and order-sensitive.
- Study notes: this file explains why algorithm init functions take only a tfm and still locate a device; it also shows the shared engine/DMA model across AES, hash, and RSA.

## `sources/bpf-next/drivers/crypto/starfive/jh7110-cryp.h`
- Purpose: shared internal header for StarFive crypto subdrivers, defining register offsets, CSR bitfields, shared device/context/request structs, and exported registration helpers.
- Important symbols: `union starfive_aes_csr`, `union starfive_hash_csr`, and `union starfive_pka_cacr/casr` expose register field layouts; `struct starfive_cryp_dev` is the per-device runtime state shared across algorithm families; `struct starfive_cryp_ctx` stores per-transform key/fallback state; `struct starfive_cryp_request_ctx` is the per-request scratch area.
- Configuration/constants: hardware mode values for AES, hash algorithm selectors, DMA register offsets, message buffer sizes, and RSA max key size are centralized here.
- Dependencies: Linux crypto hash/AES types, scatterwalk, DMAengine, IRQ types, and alignment helpers.
- Integration role: common contract used by `jh7110-cryp.c` and algorithm implementations. It also publishes `starfive_hash_register_algs()`, `starfive_rsa_register_algs()`, and AES register/unregister hooks.
- Risks: `struct starfive_cryp_request_ctx` embeds an `ahash_request` at the end and is reused across algorithm types, so reqsize calculations must remain consistent; many fields are multiplexed through unions, which keeps state compact but increases coupling between subdrivers.
- Study notes: this header is necessary to decode the AES code’s CSR writes and the shared `cryp` state machine; it also makes clear that hash/RSA support lives alongside AES in one hardware block.
