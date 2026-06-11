# Research: sources/bpf-next/arch/arm/mach-omap2/vc.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/vc.c`
Purpose: core Voltage Controller logic for OMAP3/4+, covering channel config, PMIC I2C config/timing, pre/post-scale helpers, bypass scaling, and sleep/off signaling setup. Important symbols include `omap_vc_init_channel()`, `omap_vc_pre_scale()`, `omap_vc_bypass_scale()`, `omap3_vc_set_pmic_signaling()`, `omap4_vc_set_pmic_signaling()`, plus the OMAP3/OMAP4 timing calculators and mutant/default `cfg_channel` bit layouts. Integration role: sits between `struct voltagedomain`, PMIC descriptors, PRM/SCRM registers, and VP update logic. Risks/study: many static one-time globals (`vc`, `initialized`) make ordering and multi-domain behavior subtle; timing math and PMIC register/address assumptions are board-critical.
