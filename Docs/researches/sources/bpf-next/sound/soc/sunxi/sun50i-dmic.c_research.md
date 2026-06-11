# Research: sources/bpf-next/sound/soc/sunxi/sun50i-dmic.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/sunxi/sun50i-dmic.c`
- Purpose: ASoC CPU DAI/platform driver for the Allwinner H6 digital microphone controller; capture-only, with DMAengine-backed RX and simple per-channel volume controls.
- Key symbols/config: `sun50i_dmic_dev` holds clocks/reset/regmap/DMA state; `sun50i_dmic_hw_params()` programs channel count, HPF mask, sample width, FIFO mode, MCLK family (`22.5792 MHz` vs `24.576 MHz`), sample-rate code from `dmic_rate_s`, DMA bus width, and oversample bit; probe wires MMIO regmap, `"bus"`/`"mod"` clocks, optional reset, runtime PM, and DMA PCM registration.
- Integration/risks/study notes: Depends on regmap, clk/reset, runtime PM, DMAengine PCM, and DT match `allwinner,sun50i-h6-dmic`; trigger path only toggles DRQ/global enable, so most format/rate state must already be correct; `sig_bits = 21` is notable for userspace format expectations, and remove never reasserts reset.
