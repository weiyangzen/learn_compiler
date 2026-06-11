# Research: sources/bpf-next/drivers/pmdomain/renesas/rcar-sysc.h

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-sysc.h`
Purpose: common declarations for Gen2/Gen3 Renesas SYSC tables and backend. Important symbols/configuration: power-domain flags including `PD_OFF_DELAY`, `struct rcar_sysc_area` with `chan_offs`/`chan_bit`/`isr_bit`, `struct rcar_sysc_info` with optional `.init` and extmask fields, and extern declarations for all SoC info objects. Dependencies/integration: consumed by all non-Gen4 Renesas table files and `rcar-sysc.c`. Risks/study notes: this header defines the table ABI; wrong flag or bit-field values in SoC descriptors translate directly into runtime power sequencing bugs.
