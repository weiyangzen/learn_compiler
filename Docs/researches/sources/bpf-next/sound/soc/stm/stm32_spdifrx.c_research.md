# Research: sources/bpf-next/sound/soc/stm/stm32_spdifrx.c

Source group: `group-004395-b9ef5f9504aa`
Grouped report: `Docs/researches/groups/group-004395-b9ef5f9504aa_research.md`

## `sources/bpf-next/sound/soc/stm/stm32_spdifrx.c`
Purpose: standalone STM32 S/PDIF receiver ASoC driver for capture, including PCM receive, IRQ-driven synchronization/error handling, and a secondary DMA path to capture channel-status/user bits from the CSR register stream.

Important symbols/configuration: `struct stm32_spdifrx_data` holds the regmap, kernel clock, PCM DMA, control-bit DMA channel/buffer, completions, IRQ state, and recovered channel/user data. `stm32_spdifrx_start_sync()` moves hardware into sync mode with retries and interrupt enables. `stm32_spdifrx_dma_complete()` reconstructs 24 channel-status bytes and 48 user bytes from the CSR DMA buffer. ALSA controls expose IEC958 capture status and user bits, plus mux-like controls for input selection and CS channel selection.

Dependencies: ALSA SoC and DMAEngine PCM, regmap, clock/reset frameworks, completion APIs, OF/platform driver plumbing, and Linux bitfield helpers. The matched regmap config currently only covers `"st,stm32h7-spdifrx"`.

Integration role: unlike `stm32_sai_sub.c`, this is a dedicated receive-only digital-audio block driver. It registers one capture DAI, one PCM DMA endpoint, an auxiliary control DMA channel (`"rx-ctrl"`), and exposes receiver metadata to userspace through IEC958 controls.

Risks: there are visible macro typos: `SPDIFRX_CR_INSEL_MASK` references `PDIFRX_CR_INSEL_SHIFT`, and `SPDIFRX_SR_WIDTH5_MASK` references `PDIFRX_SR_WIDTH5_SHIFT`; if those macros are used, this is a compile-time bug. In `stm32_spdifrx_isr()`, `sync_state = FIELD_GET(...) && SPDIFRX_SPDIFEN_SYNC` uses boolean `&&`, not a state comparison, so sync-state recovery logic is lossy. `stm32_spdifrx_get_ctrl_data()` ignores the return value in the public control getters, so stale/zeroed metadata can still be reported after timeout/failure.

Study notes: the interesting design point is the split between normal PCM DMA from `DR` and metadata DMA from `CSR`. To understand behavior, follow `trigger()` -> `start_sync()` -> ISR transition from SYNC to ENABLE, then separately the on-demand control-data path used by mixer controls.
