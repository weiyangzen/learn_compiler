# Research: sources/bpf-next/drivers/pmdomain/renesas/rcar-gen4-sysc.h

Source group: `group-003097-cdf1a955fcba`
Grouped report: `Docs/researches/groups/group-003097-cdf1a955fcba_research.md`

## `sources/bpf-next/drivers/pmdomain/renesas/rcar-gen4-sysc.h`
Purpose: shared declarations for Gen4 Renesas SYSC tables. Important symbols/configuration: power-domain flags (`PD_CPU`, `PD_SCU`, `PD_NO_CR`, derived macros), `struct rcar_gen4_sysc_area`, `struct rcar_gen4_sysc_info`, and extern declarations for SoC info objects. Dependencies/integration: included by Gen4 SoC table files and `rcar-gen4-sysc.c`. Risks/study notes: the area schema is intentionally simpler than Gen2/3; understanding the flag semantics is enough to read the table files.
