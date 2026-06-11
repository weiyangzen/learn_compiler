# Research: sources/bpf-next/sound/soc/fsl/fsl_esai.c

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_esai.c`
- Purpose: CPU DAI driver for Freescale/NXP ESAI, covering clock generation, TDM slotting, DMA hookup, trigger sequencing, and xrun recovery.
- Important symbols/config: `fsl_esai_divisor_cal()` computes PSR/PM/FP divider settings; `fsl_esai_set_dai_sysclk()` and `fsl_esai_set_bclk()` derive HCK/SCK; `fsl_esai_set_dai_fmt()` maps ASoC DAI format flags onto ESAI polarity/frame bits; `fsl_esai_hw_reset()` is deferred work that fully resets and restores the block after xruns on selected SoCs.
- Dependencies/integration: uses regmap, multiple clocks (`core`, `extal`, `fsys`, optional `spba`), runtime PM, shared IRQ, and `imx_pcm_dma_init()` for DMAengine PCM. OF match data selects SoC behavior via `reset_at_xrun`.
- Risks/study notes: the static global `fsl_esai_dai` is mutated in probe for synchronous mode, so multiple instances could share modified capability flags; divider code allows approximate ratios within a 0.1% window rather than requiring exact matches; reset work intentionally ignores some restore/init failures and relies on regcache to rebuild state.
