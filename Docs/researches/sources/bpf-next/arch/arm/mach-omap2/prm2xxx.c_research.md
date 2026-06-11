# Research: sources/bpf-next/arch/arm/mach-omap2/prm2xxx.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm2xxx.c`
- Purpose: OMAP2-specific PRM backend: reset-source decoding, DPLL-based reboot, module IRQ clearing, OMAP2 clockdomain sleep/wakeup helpers, and OMAP2 powerdomain next/current state translation.
- Important symbols: `omap2xxx_prm_reset_src_map`, `omap2xxx_pwrst_to_common_pwrst()`, `omap2_pwrdm_operations`, and registered backend `omap2xxx_prm_ll_data`.
- Dependencies/integration: builds on generic OMAP2/3 register helpers from `prm2xxx_3xxx.h` and common PRM registration from `prm_common.c`.
- Risks/study notes: OMAP2 power-state encoding differs from later chips (`ON=0`, `RET=1`, `OFF=3` here), so translation helpers are required and easy to overlook.
