# Research: sources/bpf-next/sound/soc/amd/renoir/acp3x-pdm-dma.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/renoir/acp3x-pdm-dma.c`
- Purpose: Renoir ACP3x PDM capture driver, including its own IRQ handler and ALSA component/DAI implementation.
- Important symbols/config: module param `pdm_gain`, `pdm_irq_handler()`, `init_pdm_ring_buffer()`, `enable_pdm_clock()`, `config_acp_dma()`, `acp_pdm_dai_trigger()`, PM restore hooks.
- Dependencies/integration: platform device `"acp_rn_pdm_dma"` created by `rn-pci-acp3x.c`, constants/types from `rn_acp3x.h`, generic `dmic-codec`, simple Renoir machine driver.
- Risks/study notes: `disable_pdm_interrupts()` uses `ext_int_ctrl |= ~PDM_DMA_INTR_MASK` instead of clearing the bitmask, which looks suspicious because it can set unrelated bits. Format table exposes `S24_LE|S32_LE` at DAI level, but runtime hw caps are `S32_LE` only.
