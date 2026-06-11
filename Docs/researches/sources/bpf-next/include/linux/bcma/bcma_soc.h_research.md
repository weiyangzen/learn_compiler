# Research: sources/bpf-next/include/linux/bcma/bcma_soc.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bcma/bcma_soc.h`
- Purpose: thin wrapper for BCMA SoC-host registration.
- Important symbols: `struct bcma_soc` packages a `bcma_bus` with owning `device`; exported init/register helpers `bcma_host_soc_register`, `bcma_host_soc_init`, and generic `bcma_bus_register`.
- Dependencies: `bcma.h`.
- Integration role: platform/arch code for on-SoC BCMA instances uses this to bootstrap a BCMA bus outside PCI/SDIO host modes.
- Risks: minimal API surface; the real behavior lives elsewhere.
- Study notes: conceptually this is the entry point for non-PCI BCMA discovery.
