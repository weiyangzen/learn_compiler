# Research: sources/bpf-next/sound/soc/atmel/Kconfig

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/Kconfig`
Purpose: configuration matrix for Atmel/Microchip ASoC platform and machine drivers. Important items are the hidden helper symbols (`SND_ATMEL_SOC_PDC`, `SND_ATMEL_SOC_DMA`, `SND_ATMEL_SOC_SSC`) and the visible feature toggles for SSC, CLASSD, PDMIC, I2S, WM8904, WM8731, MCC, SPDIF, and PDMC; it integrates by selecting the lower layers required by each board/platform driver. Study note: the split between SSC core and PDC/DMA backends makes dependency resolution non-obvious.
