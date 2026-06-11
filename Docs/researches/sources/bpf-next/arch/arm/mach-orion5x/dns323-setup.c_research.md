# Research: sources/bpf-next/arch/arm/mach-orion5x/dns323-setup.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-orion5x/dns323-setup.c`
Purpose: full legacy board support for D-Link DNS-323 across A1/B1/C1 hardware revisions. Important symbols cover revision detection (`dns323_identify_rev()` via SoC ID and raw PHY SMI reads), NOR partition map, MAC extraction from flash, multiple LED/button/I2C/power-off configurations, SATA quirks, and the `MACHINE_START` descriptor. Integration role: one of the more complete board files, composing shared Orion init with lots of revision-specific peripheral glue. Risks/study: many raw GPIO/register side effects, duplicated parser helpers, and revision heuristics based on direct PHY access are maintenance-heavy.
