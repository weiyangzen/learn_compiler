# Research: sources/bpf-next/arch/arm/mach-bcm/bcm63xx_pmb.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/bcm63xx_pmb.c`
- Purpose and role: powers on secondary BCM63138 CPUs by programming Broadcom PMB/BPCM registers.
- Key symbols/config: register bit definitions for `ARM_CONTROL` / `ARM_PWR_CONTROL(x)`, `bpcm_wr_rd_mask()`, `bcm63xx_pmb_get_resources()`, and `bcm63xx_pmb_power_on_cpu()`.
- Dependencies, risks, study notes: depends on reset phandles, PMB accessors `bpcm_rd/wr`, and CPU DT nodes. The power sequencing is stateful and lock-protected; any mismatch between DT reset cells and hardware expectations breaks SMP boot.
