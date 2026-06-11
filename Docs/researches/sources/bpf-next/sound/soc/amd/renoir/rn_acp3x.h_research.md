# Research: sources/bpf-next/sound/soc/amd/renoir/rn_acp3x.h

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/renoir/rn_acp3x.h`
- Purpose: Renoir local ABI header for PDM-focused ACP3.1 support.
- Important symbols/config: device IDs, power/reset/status masks, PDM constants (`PDM_DMA_STAT`, `PDM_DMA_INTR_MASK`, `ACP_WOV_GAIN_CONTROL`, `ACP_COUNTER`), `struct pdm_dev_data`, `struct pdm_stream_instance`, `rn_readl()/rn_writel()`.
- Dependencies/integration: included by all Renoir source files; also declares external `snd_amd_acp_find_config()`.
- Risks/study notes: like Raven/Vangogh, MMIO helpers subtract a physical base constant, so address arithmetic in callers must stay consistent with absolute register defines.
