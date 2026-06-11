# Research: sources/bpf-next/drivers/rapidio/switches/Kconfig

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/switches/Kconfig`
- Purpose: Kconfig menu for RapidIO switch-family drivers.
- Important symbols/configuration: `RAPIDIO_CPS_XX`, `RAPIDIO_CPS_GEN2`, and `RAPIDIO_RXS_GEN3` are independent tristate options for Gen1 CPS, Gen2 CPS, and Gen3 RXS IDT switch support.
- Dependencies: selected features map directly to objects in the local `Makefile`; no extra dependency clauses beyond tristate presence are shown here.
- Integration role: controls whether switch-specific `rio_driver` modules are built and thus whether generic routing/EM logic gets overridden by family-specific ops.
- Risks: typo text says `ITD` instead of `IDT` in two help entries; otherwise this is straightforward build-time plumbing.
- Study notes: these options matter because `rio.c` falls back to generic route-table handling when family drivers are absent.
