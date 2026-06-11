# Research: sources/bpf-next/sound/soc/stm/Kconfig

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/stm/Kconfig`
- Purpose: Kconfig menu for STM32 ASoC blocks: SAI, I2S, SPDIFRX, and DFSDM capture.
- Dependencies/integration: all entries depend on `SND_SOC`; SAI/I2S/SPDIFRX also depend on `COMMON_CLK` and `OF`-style STM32 platform conditions; most select `SND_SOC_GENERIC_DMAENGINE_PCM`, while DFSDM additionally selects `SND_SOC_DMIC` and `IIO_BUFFER_CB`.
- Risks/study notes: these symbols reveal the architectural split: SAI/I2S/SPDIFRX are DMAengine-driven serial blocks, while DFSDM bridges from the IIO subsystem into ASoC.
