# Research: sources/bpf-next/sound/soc/dwc/dwc-i2s.c

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/dwc/dwc-i2s.c`
Purpose: Core ASoC CPU DAI driver for Synopsys DesignWare I2S controllers, supporting playback/capture, DMA or optional PIO, TDM slots, master/slave formats, runtime PM, and some StarFive JH7110-specific clock/reset setup.

Important symbols/configuration: `dw_i2s_dev` state lives in `local.h`; this file provides register accessors, IRQ handling, DMA enable/disable, stream start/stop, DAI ops (`hw_params`, `prepare`, `trigger`, `set_fmt`, `set_tdm_slot`), component suspend/resume, and probe/remove. Hardware capability discovery comes from `dw_configure_dai()` by reading `I2S_COMP_PARAM_*` registers and translating them into ALSA formats/rates/channels. JH7110 helpers (`jh7110_i2s_*`) configure clock trees and reset/syscon sequencing for master/slave TX/RX variants.

Dependencies/integration: Depends on clocks, resets, MMIO, optional syscon, runtime PM, dmaengine PCM, the optional local PIO PCM layer, and platform data or DT matching. Probe supports two configuration models: platform-data-driven (`dw_configure_dai_by_pd`) and DT/self-describing hardware (`dw_configure_dai_by_dt`). It registers one CPU DAI plus either a PIO PCM component (`dw_pcm_register`) when IRQ is present or a dmaengine PCM when using DMA.

Risks: `dev->active` is incremented/decremented in trigger paths with no explicit underflow guard; bad trigger sequencing could mis-handle controller shutdown. JH7110 paths special-case both clock setup and PCM registration, increasing platform-specific complexity. IRQ handler PIO comments note “only two channels supported”; broader multichannel hardware is configured elsewhere, so PIO mode is more limited than DMA mode. In `dw_configure_dai_by_pd()` and `dw_configure_dai_by_dt()`, the FIFO-size calculations use shifts/divisions in a compact way that deserve scrutiny when changing word-size tables.

Study notes: The file’s control flow is probe-time capability discovery -> ALSA hw_params configure registers/clock -> trigger start/stop toggles controller/DMA/IRQs. `set_tdm_slot()` enforces 32-bit slots, identical TX/RX masks, up to 16 slots, and stores first/last active slot MMIO offsets for the PIO path. Resume replays per-stream register programming by walking active DAIs.
