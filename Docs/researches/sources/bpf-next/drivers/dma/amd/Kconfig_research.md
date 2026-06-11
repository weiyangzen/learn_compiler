# Research: sources/bpf-next/drivers/dma/amd/Kconfig

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/Kconfig`
- Purpose: AMD-specific DMA driver selection; defines `AMD_AE4DMA`, `AMD_PTDMA`, and `AMD_QDMA` with their architecture/bus dependencies and framework selects.
- Dependencies/integration: pulled from `drivers/dma/Kconfig`; `AMD_AE4DMA` explicitly depends on `AMD_PTDMA`, confirming that AE4 reuses PTDMA common code rather than standing alone. Risks/study notes: AE4 and PTDMA both select `DMA_VIRTUAL_CHANNELS`, while QDMA also selects `REGMAP_MMIO`, hinting at a more register-abstraction-heavy implementation.
