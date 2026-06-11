# Research: sources/bpf-next/sound/soc/fsl/fsl_aud2htx.c

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_aud2htx.c`
- Purpose: simple ASoC CPU DAI driver for the NXP AUD2HTX hardware block, apparently transmit-only and DMA-driven.
- Important symbols: `fsl_aud2htx_trigger()` toggles enable/data-enable bits; `fsl_aud2htx_dai_probe()` programs watermark/IRQ-mask defaults and attaches DMA params; `fsl_aud2htx_probe()` sets up regmap, IRQ, clock, runtime PM, DMAengine PCM, and component/DAI registration.
- Configuration surface: single DT compatible `"fsl,imx8mp-aud2htx"`; bus clock named `"bus"`; DMA channel name `"tx"` and FIFO write address `res->start + AUD2HTX_WR`.
- Dependencies: `fsl_aud2htx.h` for register definitions, DMAengine PCM, regmap, runtime PM, and `imx-pcm.h`.
- Integration role: low-level CPU DAI block that can be used by a machine driver such as `fsl-asoc-card.c` via the `"CPU-Playback"` stream name.
- Risks: ISR is effectively empty; capture DMA params are initialized in the struct but no capture DAI stream is exposed; regcache is switched to cache-only before any explicit runtime resume, so correctness depends on PM-managed access ordering.
- Study notes: this file is intentionally small; most complexity is delegated to generic DMAengine PCM and whatever machine driver links the DAI.
