# Research: sources/bpf-next/arch/arm/mach-omap2/prm2xxx_3xxx.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx_3xxx.c`
- Purpose: shared OMAP2/3 PRM mechanics: hardreset assert/deassert, powerdomain memory/logic state accessors, transition wait, and clockdomain wake dependency control.
- Important symbols: `omap2_prm_deassert_hardreset()` uses `omap_test_timeout()`; `omap2_pwrdm_wait_transition()` polls `OMAP_INTRANSITION_MASK`; wkdep helpers operate on `PM_WKDEP`.
- Dependencies/integration: reused directly by OMAP2 and OMAP3 backends, and exported through `pwrdm_ops` assembly in those backends.
- Risks/study notes: several helpers assume caller-provided metadata is valid (`pwrdm->prcm_offs`, bank masks, `clkdm->dep_bit`); no structural validation here.
