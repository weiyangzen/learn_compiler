# Research: sources/bpf-next/drivers/crypto/stm32/stm32-cryp.c

Source group: `group-001250-891f27de24df`
Grouped report: `Docs/researches/groups/group-001250-891f27de24df_research.md`

## `sources/bpf-next/drivers/crypto/stm32/stm32-cryp.c`
- Purpose: unified STM32/Ux500 symmetric crypto driver covering AES/DES/3DES skcipher modes and AES-GCM/CCM AEAD, using the crypto engine plus DMA or IRQ-driven FIFO I/O.
- Core architecture: `struct stm32_cryp` is the device/runtime state; `struct stm32_cryp_ctx` holds per-TFM key/mode data; `struct stm32_cryp_caps` abstracts SoC register layout and quirks. Request preparation (`stm32_cryp_prepare_req()`) derives mode flags, payload/header lengths, DMA strategy, then `stm32_cryp_hw_init()` programs key, IV, and special GCM/CCM phases.
- Important symbols/config: mode flags `FLG_AES`, `FLG_CBC`, `FLG_GCM`, `FLG_ENCRYPT`; register bits like `CR_CRYPEN`, `CR_DEC_NOT_ENC`, `CR_PH_*`; DMA modes `NO_DMA`, `DMA_PLAIN_SG`, `DMA_NEED_SG_TRUNC`; capability tables `ux500_data`, `f7_data`, `mp1_data`. Ux500 needs key bit-swizzling via `ux500_swizzle_key()`.
- Data path: normal block modes go through `stm32_cryp_cipher_one_req()`; GCM/CCM go through `stm32_cryp_aead_one_req()`. DMA helpers truncate/clone SG lists when tail alignment is unsuitable; IRQ handlers feed/read blocks for CPU mode and also implement GCM/CCM padding workarounds and CTR carry handling.
- Integration role: platform driver matched by DT compatibles (`stericsson,ux500-cryp`, `st,stm32f756-cryp`, `st,stm32mp1-cryp`), runtime PM managed, registers skcipher algorithms plus AEADs when `aeads_support` is true.
- Dependencies: crypto engine, skcipher/aead internals, DMAengine, scatterwalk, runtime PM, reset/clock frameworks, device tree match data.
- Risks: a lot of correctness is encoded in per-SoC quirks (`padding_wa`, `swap_final`, `kp_mode`, `linear_aes_key`), so mismatched DT/caps would silently corrupt data. DMA error paths are intricate and some branches return after mapping/preparation failures without obvious cleanup in the same function. `pm_runtime_get_sync()` in `stm32_cryp_hw_init()` is not checked before hardware access.
