# Research: sources/bpf-next/sound/soc/spear/spdif_in.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/spear/spdif_in.c`
- Purpose: capture-only SPDIF input DAI using SPEAr DMA and an IRQ-driven error/status path.
- Important symbols/config: `spdif_in_configure()` initializes controller format/threshold/IRQ mask; `.hw_params()` only stores the chosen PCM format; `.trigger()` enables/disables clocking and sampling; IRQ handler logs FIFO/range faults.
- Dependencies/integration/risks: depends on platform data for DMA filter/reset callback, a clock, MMIO, and `devm_spear_pcm_platform_register()`. Visible risks: uses legacy `clk_enable()`/`clk_disable()` API and supports only capture, with actual sample format switching deferred until trigger time.
