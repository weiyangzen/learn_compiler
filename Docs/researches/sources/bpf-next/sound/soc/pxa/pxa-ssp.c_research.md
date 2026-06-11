# Research: sources/bpf-next/sound/soc/pxa/pxa-ssp.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/pxa/pxa-ssp.c`
Purpose: Main PXA SSP CPU DAI driver covering I2S/DSP modes, clock sourcing, PLL/divider setup, TDM slots, DMA setup, suspend/resume, and trigger control. Important symbols: `struct ssp_priv` stores requested SSP device, external clock, sysclk, and deferred DAI format; `pxa_ssp_set_dai_sysclk()`, `pxa_ssp_set_pll()`, and `pxa_ssp_set_dai_tdm_slot()` manage transport clock topology; `pxa_ssp_configure_dai_fmt()` defers physical format programming until hw_params; `pxa_ssp_hw_params()` computes DMA bus width, data size, PLL/divider settings, and I2S frame geometry. Dependencies: PXA SSP core (`pxa2xx_ssp.h`), DMAengine PCM helpers from `pxa2xx-lib`, OF or legacy SSP reservation APIs, and ASoC core. Integration role: reusable SSP DAI/platform endpoint for machine drivers that need audio over SSP, with the component also hosting PCM callbacks. Risks/study notes: there is a lot of hardware-specific state coupling across deferred `set_fmt`, TDM slot programming, and sysclk choice; network/TDM mode requires slots be configured first or `hw_params()` fails.
