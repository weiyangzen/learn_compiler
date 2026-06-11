# Research: sources/bpf-next/drivers/dma/lgm/Makefile

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/lgm/Makefile`
- Purpose: build rule wiring `CONFIG_INTEL_LDMA` to `lgm-dma.o`.
- Important symbols/configuration: `obj-$(CONFIG_INTEL_LDMA) += lgm-dma.o`.
- Dependencies/integration/risk/study notes: integrates directly with kernel build selection; no visible runtime risk beyond the Kconfig dependency.
