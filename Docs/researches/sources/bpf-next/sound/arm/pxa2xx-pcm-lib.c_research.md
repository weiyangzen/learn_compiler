# Research: sources/bpf-next/sound/arm/pxa2xx-pcm-lib.c

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/arm/pxa2xx-pcm-lib.c`
- Purpose: shared DMAengine-based PCM helper library for PXA2xx ASoC drivers.
- Important symbols/config: `pxa2xx_pcm_hardware` defines 16/24/32-bit LE formats and buffer limits; `pxa2xx_pcm_open()` installs hardware constraints and requests the DMA slave channel named by DAI DMA data; `pxa2xx_pcm_hw_params()` converts ALSA hw_params into a `dma_slave_config`.
- Dependencies/integration: depends on ASoC runtime helpers, DMAengine PCM core, and PXA DMA bindings; also exports component-style wrappers (`pxa2xx_soc_pcm_*`) for direct use by ASoC components.
- Risks/study notes: when no DMA params are attached, several helpers return success without doing setup, so calling code must ensure DMA metadata is actually present; the “period/buffer bytes must be multiples of 32” rule is a hardware workaround baked into the generic helper.
