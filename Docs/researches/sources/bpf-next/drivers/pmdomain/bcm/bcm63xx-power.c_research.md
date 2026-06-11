# Research: sources/bpf-next/drivers/pmdomain/bcm/bcm63xx-power.c

Source group: `group-003094-779efab20b91`
Grouped report: `Docs/researches/groups/group-003094-779efab20b91_research.md`

## `sources/bpf-next/drivers/pmdomain/bcm/bcm63xx-power.c`
Purpose: simple genpd provider for BCM63xx SoCs where power domains are controlled by bitfields in one MMIO register. Important symbols: `bcm63xx_power_dev`, `bcm63xx_power`, state helpers `bcm63xx_power_get_state/set_state`, probe logic that builds domains from SoC-specific tables, and match tables for bcm6318/6328/6362/63268. Dependencies: MMIO, spinlocks, OF match data, dt-binding power bit IDs, and generic PM domains. Integration role: each table entry becomes one genpd whose on/off maps to clearing/setting a single bit; initial domain state is read from hardware and passed to `pm_genpd_init`. Risks: masks are assumed single-bit and active-low; if hardware state read fails or the table is wrong, genpd initial state becomes misleading; there is no remove path. Study notes: this is the most straightforward provider in the set, good for understanding the genpd onecell pattern with minimal hardware complexity.
