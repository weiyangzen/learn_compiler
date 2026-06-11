# Research: sources/bpf-next/sound/soc/amd/ps/ps-pdm-dma.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/ps/ps-pdm-dma.c`
- Purpose: PDM capture DMA engine for Pink Sardine ACP6.3/7.x, exposing an ALSA CPU DAI/component and managing ACP WOV/PDM hardware.
- Important symbols/config: module param `pdm_gain`, hardware caps `acp63_pdm_hardware_capture`, DMA setup `acp63_config_dma()`, ring-buffer init `acp63_init_pdm_ring_buffer()`, trigger `acp63_pdm_dai_trigger()`, PM hooks `acp63_pdm_resume()/suspend()`.
- Dependencies/integration: child platform device `"acp_ps_pdm_dma"` from the PCI driver, generic DMIC machine driver, MMIO/register constants from `acp63.h`, shared `acp_lock` from the parent `acp63_dev_data`.
- Risks/study notes: capture-only path, fixed 48 kHz stereo `S32_LE`. Interrupt enable/disable is mutex-protected because the shared interrupt-control register is also touched by other ACP blocks. Resume restores DMA page tables and ring-buffer programming from `runtime->private_data`, so stale stream state would matter.
