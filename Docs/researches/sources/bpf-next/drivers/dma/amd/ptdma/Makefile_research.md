# Research: sources/bpf-next/drivers/dma/amd/ptdma/Makefile

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ptdma/Makefile`
- Purpose: PTDMA object composition; common core is `ptdma-dev.o`, `ptdma-dmaengine.o`, `ptdma-debugfs.o`, with PCI front-end added under `CONFIG_PCI`.
- Dependencies/integration: this is the base shared code AE4 depends on through Kconfig and headers. Study notes: PTDMA’s split cleanly separates hardware control, DMAengine glue, debugfs, and bus transport.
