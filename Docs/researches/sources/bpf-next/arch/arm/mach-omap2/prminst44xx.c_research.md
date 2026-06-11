# Research: sources/bpf-next/arch/arm/mach-omap2/prminst44xx.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prminst44xx.c`
- Purpose: partition-aware PRM instance accessor layer for OMAP4-style PRM hardware, including PRCM_MPU support and generic hardreset helpers.
- Important symbols: `_prm_bases[]`, `omap_prm_base_init()`, `omap4_prminst_{read,write,rmw}_inst_reg()`, `omap4_prminst_{assert,deassert,is_hardreset_asserted}()`, and `omap4_prminst_global_warm_sw_reset()`.
- Dependencies/integration: depends on both `prm_base` and `prcm_mpu_base` having been installed; `prm44xx.c` and generic wrappers call into this layer.
- Risks/study notes: accessors `BUG_ON()` invalid partitions or missing bases, so initialization order matters. `prm_dev_inst` is a mutable singleton that selects the device PRM instance used for global operations.
