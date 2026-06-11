# Research: sources/bpf-next/arch/arm/mach-omap2/prm2xxx_3xxx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx_3xxx.h`
- Purpose: shared OMAP2/3 PRM register offsets plus inline register access helpers.
- Important symbols: inline `omap2_prm_read_mod_reg()`, `omap2_prm_write_mod_reg()`, `omap2_prm_rmw_mod_reg_bits()`, `omap2_prm_read_mod_bits_shift()`.
- Dependencies/integration: foundational include for nearly all OMAP2/3 PRM code; relies on global `prm_base.va`.
- Risks/study notes: these helpers do raw pointer arithmetic on `prm_base.va`; using them before `omap2_prm_base_init()` would be catastrophic.
