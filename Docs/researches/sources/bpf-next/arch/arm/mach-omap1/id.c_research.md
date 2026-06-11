# Research: sources/bpf-next/arch/arm/mach-omap1/id.c

Source group: `group-000701-19a8d9004ff7`
Grouped report: `Docs/researches/groups/group-000701-19a8d9004ff7_research.md`

## `sources/bpf-next/arch/arm/mach-omap1/id.c`
Purpose: detects OMAP1 CPU/revision by reading several ID registers and matching against `omap_ids[]`. Important symbols: `omap_get_jtag_id()`, `omap_get_die_rev()`, `omap_check_revision()`, exported `omap_rev()`, `omap_revision`. Dependencies/integration: uses low-level `omap_readl()` accessors, fills global `system_serial_high/low`, and feeds SoC classification helpers used elsewhere. Risks/study notes: detection is heuristic because hardware ID registers are inconsistent across variants; matching is performed in three increasingly specific passes, and `omap_ids[]` contains duplicate-looking entries, suggesting accumulated board/errata knowledge rather than a clean taxonomy.
