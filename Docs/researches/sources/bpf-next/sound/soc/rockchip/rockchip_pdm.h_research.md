# Research: sources/bpf-next/sound/soc/rockchip/rockchip_pdm.h

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_pdm.h`
- Purpose: Register and bitfield definitions for the Rockchip PDM controller.
- Important symbols: Defines control registers (`PDM_CTRL0/1`, `PDM_CLK_CTRL`, `PDM_DMA_CTRL`, etc.), path and sample-rate fields, HPF settings, DMA thresholds, and RX start/clear bits.
- Dependencies/integration: Used by `rockchip_pdm.c`; several macros encode hardware ABI for version-specific clock/filter programming.
- Study notes: `PDM_CLK_CTRL` carries both path-map and decimation/clocking fields, so callers must update masks carefully to avoid clobbering routing.
