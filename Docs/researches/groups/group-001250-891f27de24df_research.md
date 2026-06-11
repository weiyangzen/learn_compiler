## `sources/bpf-next/drivers/crypto/starfive/jh7110-hash.c`
- Purpose: StarFive JH7110 async hash/HMAC driver registering SHA-224/256/384/512 and SM3, plus HMAC variants, through the kernel crypto engine.
- Core flow: `starfive_hash_digest()` is the hardware entrypoint for one-shot hashing. It fills `starfive_cryp_request_ctx`, stores it in `ctx->rctx`, and queues to `crypto_transfer_hash_request_to_engine()`. `starfive_hash_one_request()` resets the block, optionally loads an HMAC key, DMA-pushes each SG segment to the hash FIFO, starts finalization, waits for completion, then reads digest words from `STARFIVE_HASH_SHARDR`.
- Important symbols/config: register block at `STARFIVE_HASH_REGS_OFFSET`; polling helpers `starfive_hash_wait_busy()`, `_wait_hmac_done()`, `_wait_key_done()`; DMA helpers `starfive_hash_dma_init()` / `_xfer()`; HMAC long-key handling via `starfive_hash_setkey()` + `starfive_hash_long_setkey()`. `STARFIVE_HASH_BUFLEN` is `SHA512_BLOCK_SIZE`.
- Integration pattern: incremental API methods `init/update/final/finup/export/import` are delegated to a fallback ahash transform (`ctx->ahash_fbk`), while only `digest` uses hardware. `starfive_hash_init_tfm()` allocates fallback algorithms like `sha256-lib`, `hmac-sha256-lib`, `sm3-lib`.
- Dependencies: Linux crypto engine/ahash core, DMAengine scatterlists, StarFive register definitions and CSR unions from `jh7110-cryp.h`.
- Risks: `ctx->rctx` is stored in the per-TFM context and then consumed later in engine work, which is a concurrency hazard if the same transform serves multiple queued requests. Hardware acceleration is effectively one-shot only; streamed hashing state lives entirely in fallback software, so behavior/perf differs sharply between `digest` and `update/final`.

## `sources/bpf-next/drivers/crypto/starfive/jh7110-rsa.c`
- Purpose: StarFive RSA `akcipher` driver implementing modular exponentiation on the JH7110 PKA block, with fallback to `rsa-generic`.
- Core flow: key material is parsed with `rsa_parse_pub_key()` / `rsa_parse_priv_key()`, normalized into `struct starfive_rsa_key`, then `starfive_rsa_enc_core()` copies input SG data into request scratch space, left-pads to word alignment, and runs `starfive_rsa_cpu_start()`. That routine converts operands into Montgomery form, performs square-and-multiply using `CRYPTO_CMD_AARN`/`AERN`, then converts back.
- Important symbols/config: PKA registers at `STARFIVE_PKA_REGS_OFFSET`; commands `CRYPTO_CMD_PRE`, `ARN`, `AERN`, `AARN`; reset value `STARFIVE_RSA_RESET`; bit extraction helper `starfive_rsa_get_nbit()`. `starfive_rsa_max_size()` reports hardware modulus size when loaded, else fallback size.
- Integration role: `starfive_rsa_init_tfm()` allocates fallback `rsa-generic`; oversize moduli (`raw_key.n_sz > STARFIVE_RSA_MAX_KEYSZ + 1`) leave `rsa_key.key_sz == 0`, causing encrypt/decrypt to route through fallback. Registration is a single `akcipher_alg` named `rsa` / `starfive-rsa`.
- Dependencies: kernel akcipher/rsa internals, StarFive cryp context definitions from `jh7110-cryp.h`, PKA status bits/constants from that header.
- Risks: same shared `ctx->rctx` pattern as the hash driver can race across concurrent requests on one TFM. The implementation is fully synchronous in encrypt/decrypt, so it does not use the crypto engine queue and may block the caller on long exponentiations. Output length is validated against `key_sz`, but the code shown does not update `req->dst_len`, so caller-visible size handling depends on external API expectations.

## `sources/bpf-next/drivers/crypto/stm32/Kconfig`
- Purpose: build-time enablement for STM32 HASH and CRYP accelerators.
- `CRYPTO_DEV_STM32_HASH`: gated by `ARCH_STM32 || ARCH_U8500` and `HAS_DMA`; selects `CRYPTO_HASH`, MD5, SHA1, SHA256, SHA512, SHA3, and `CRYPTO_ENGINE`.
- `CRYPTO_DEV_STM32_CRYP`: gated by `ARCH_STM32 || ARCH_U8500`; selects `CRYPTO_HASH`, `CRYPTO_ENGINE`, and `CRYPTO_LIB_DES`.
- Integration role: these symbols directly control whether `stm32-hash.o` and `stm32-cryp.o` are linked.
- Study note: the Kconfig dependencies reflect feature split: HASH explicitly requires DMA support, while CRYP does not, because the driver has IRQ/CPU fallback paths.

## `sources/bpf-next/drivers/crypto/stm32/Makefile`
- Purpose: object selection for STM32 crypto drivers.
- `CONFIG_CRYPTO_DEV_STM32_HASH` builds `stm32-hash.o`; `CONFIG_CRYPTO_DEV_STM32_CRYP` builds `stm32-cryp.o`.
- Integration role: minimal but important linkage point from Kconfig symbols into the kernel build.

## `sources/bpf-next/drivers/crypto/stm32/stm32-cryp.c`
- Purpose: unified STM32/Ux500 symmetric crypto driver covering AES/DES/3DES skcipher modes and AES-GCM/CCM AEAD, using the crypto engine plus DMA or IRQ-driven FIFO I/O.
- Core architecture: `struct stm32_cryp` is the device/runtime state; `struct stm32_cryp_ctx` holds per-TFM key/mode data; `struct stm32_cryp_caps` abstracts SoC register layout and quirks. Request preparation (`stm32_cryp_prepare_req()`) derives mode flags, payload/header lengths, DMA strategy, then `stm32_cryp_hw_init()` programs key, IV, and special GCM/CCM phases.
- Important symbols/config: mode flags `FLG_AES`, `FLG_CBC`, `FLG_GCM`, `FLG_ENCRYPT`; register bits like `CR_CRYPEN`, `CR_DEC_NOT_ENC`, `CR_PH_*`; DMA modes `NO_DMA`, `DMA_PLAIN_SG`, `DMA_NEED_SG_TRUNC`; capability tables `ux500_data`, `f7_data`, `mp1_data`. Ux500 needs key bit-swizzling via `ux500_swizzle_key()`.
- Data path: normal block modes go through `stm32_cryp_cipher_one_req()`; GCM/CCM go through `stm32_cryp_aead_one_req()`. DMA helpers truncate/clone SG lists when tail alignment is unsuitable; IRQ handlers feed/read blocks for CPU mode and also implement GCM/CCM padding workarounds and CTR carry handling.
- Integration role: platform driver matched by DT compatibles (`stericsson,ux500-cryp`, `st,stm32f756-cryp`, `st,stm32mp1-cryp`), runtime PM managed, registers skcipher algorithms plus AEADs when `aeads_support` is true.
- Dependencies: crypto engine, skcipher/aead internals, DMAengine, scatterwalk, runtime PM, reset/clock frameworks, device tree match data.
- Risks: a lot of correctness is encoded in per-SoC quirks (`padding_wa`, `swap_final`, `kp_mode`, `linear_aes_key`), so mismatched DT/caps would silently corrupt data. DMA error paths are intricate and some branches return after mapping/preparation failures without obvious cleanup in the same function. `pm_runtime_get_sync()` in `stm32_cryp_hw_init()` is not checked before hardware access.

## `sources/bpf-next/drivers/crypto/stm32/stm32-hash.c`
- Purpose: STM32/Ux500 async hash/HMAC driver for MD5, SHA1, SHA2, and SHA3, supporting exported/imported state, CPU FIFO mode, DMA mode, and SoC-specific quirks.
- Core architecture: `stm32_hash_ctx` holds per-TFM flags/HMAC key/fallback shash; `stm32_hash_state` is the resumable hashing state (software buffer plus saved hardware context registers); `stm32_hash_request_ctx` tracks SG/DMA/bookkeeping per request. `stm32_hash_one_request()` restores context if needed, prepares/aligned SGs, then runs either CPU or DMA transmission.
- Important symbols/config: control/status register bits `HASH_CR_INIT`, `HASH_CR_MODE`, `HASH_CR_LKEY`, `HASH_SR_BUSY`, `HASH_STR_DCAL`; feature flags `HASH_FLAGS_*`; per-SoC pdata `stm32_hash_pdata_*` describing algorithm encoding shift, MDMAT support, secure-context requirement, empty-message bug, and Ux500 mode. `hash_swap_reg()` computes how many context registers must be saved/restored for each algorithm/HMAC combination.
- Data path: CPU mode buffers until at least one block-plus-word is ready, then writes words directly to `HASH_DIN`. DMA mode uses `stm32_hash_prepare_request()` and `stm32_hash_align_sgs()` to ensure hardware/DMA alignment, optionally copying into temporary pages. Finalization handles HMAC key replay and last-block constraints with `HASH_CR_DMAA`/`HASH_CR_MDMAT`.
- Integration role: platform driver matched for `stericsson,ux500-hash`, `st,stm32f456-hash`, `st,stm32f756-hash`, `st,stm32mp13-hash`; registers only the algorithms supported by the matched pdata. Ux500 additionally allocates software `shash` fallback for broken empty-message handling.
- Dependencies: crypto engine and ahash core, MD5/SHA1/SHA2/SHA3 headers, DMAengine, scatterwalk, runtime PM/reset/clock subsystems.
- Risks: the CPU/DMA/HMAC/final/context-save state machine is dense and easy to break. `stm32_hash_register_algs()` has a suspicious unwind loop that appears unable to cleanly unregister partially registered algorithms across groups after an error. DMA alignment fallback allocates temporary pages and rewrites SG topology, so memory-lifetime and state-save correctness are key study points.
