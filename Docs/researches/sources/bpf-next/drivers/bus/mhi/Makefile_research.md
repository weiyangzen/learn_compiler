# Research: sources/bpf-next/drivers/bus/mhi/Makefile

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/Makefile`
- Purpose: top-level build wiring for MHI host and endpoint stacks.
- Important symbols/config: `obj-$(CONFIG_MHI_BUS) += host/`, `obj-$(CONFIG_MHI_BUS_EP) += ep/`.
- Dependencies/integration: build inclusion is split cleanly by host vs endpoint config symbols.
- Study notes: there is no shared object at this layer; common code is header-only (`common.h`).
