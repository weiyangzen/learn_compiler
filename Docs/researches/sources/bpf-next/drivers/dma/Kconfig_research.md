# Research: sources/bpf-next/drivers/dma/Kconfig

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/Kconfig`
- Purpose: top-level Kconfig for the DMA engine framework; defines `DMADEVICES`, debug toggles, core symbols like `DMA_ENGINE`, `DMA_VIRTUAL_CHANNELS`, `DMA_ACPI`, `DMA_OF`, many driver entries, and client options like `ASYNC_TX_DMA` and `DMATEST`.
- Dependencies/integration: this is the build-time control plane for the entire `drivers/dma` subtree and pulls in vendor sub-Kconfigs, including the AMD subtree in this work item. Risks/study notes: many drivers rely on `select`, so dependency propagation is nontrivial; `DMA_ENGINE_RAID` and some others are internal collector symbols rather than user-facing features.
