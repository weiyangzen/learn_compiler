# Research: sources/bpf-next/drivers/crypto/stm32/stm32-hash.c

Source group: `group-001250-891f27de24df`
Grouped report: `Docs/researches/groups/group-001250-891f27de24df_research.md`

## `sources/bpf-next/drivers/crypto/stm32/stm32-hash.c`
- Purpose: STM32/Ux500 async hash/HMAC driver for MD5, SHA1, SHA2, and SHA3, supporting exported/imported state, CPU FIFO mode, DMA mode, and SoC-specific quirks.
- Core architecture: `stm32_hash_ctx` holds per-TFM flags/HMAC key/fallback shash; `stm32_hash_state` is the resumable hashing state (software buffer plus saved hardware context registers); `stm32_hash_request_ctx` tracks SG/DMA/bookkeeping per request. `stm32_hash_one_request()` restores context if needed, prepares/aligned SGs, then runs either CPU or DMA transmission.
- Important symbols/config: control/status register bits `HASH_CR_INIT`, `HASH_CR_MODE`, `HASH_CR_LKEY`, `HASH_SR_BUSY`, `HASH_STR_DCAL`; feature flags `HASH_FLAGS_*`; per-SoC pdata `stm32_hash_pdata_*` describing algorithm encoding shift, MDMAT support, secure-context requirement, empty-message bug, and Ux500 mode. `hash_swap_reg()` computes how many context registers must be saved/restored for each algorithm/HMAC combination.
- Data path: CPU mode buffers until at least one block-plus-word is ready, then writes words directly to `HASH_DIN`. DMA mode uses `stm32_hash_prepare_request()` and `stm32_hash_align_sgs()` to ensure hardware/DMA alignment, optionally copying into temporary pages. Finalization handles HMAC key replay and last-block constraints with `HASH_CR_DMAA`/`HASH_CR_MDMAT`.
- Integration role: platform driver matched for `stericsson,ux500-hash`, `st,stm32f456-hash`, `st,stm32f756-hash`, `st,stm32mp13-hash`; registers only the algorithms supported by the matched pdata. Ux500 additionally allocates software `shash` fallback for broken empty-message handling.
- Dependencies: crypto engine and ahash core, MD5/SHA1/SHA2/SHA3 headers, DMAengine, scatterwalk, runtime PM/reset/clock subsystems.
- Risks: the CPU/DMA/HMAC/final/context-save state machine is dense and easy to break. `stm32_hash_register_algs()` has a suspicious unwind loop that appears unable to cleanly unregister partially registered algorithms across groups after an error. DMA alignment fallback allocates temporary pages and rewrites SG topology, so memory-lifetime and state-save correctness are key study points.
