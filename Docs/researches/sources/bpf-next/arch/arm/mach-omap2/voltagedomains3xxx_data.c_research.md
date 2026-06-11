# Research: sources/bpf-next/arch/arm/mach-omap2/voltagedomains3xxx_data.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/voltagedomains3xxx_data.c`
Purpose: OMAP3/AM35xx voltage-domain definitions and family init. Key symbols are scalable `omap3_voltdm_mpu`/`core`, VFSM layouts, optional OPP voltage-table selection under `CONFIG_PM_OPP`, and assignment of `vp_param`/`vc_param` before `voltdm_init()`. Integration role: binds OMAP3 PRM accessors, VC/VP instances, sysclk name `sys_ck`, and OPP tables into the generic voltage framework. Risks/study: AM35xx uses stub domains with only names, so callers must not assume scalability across all “OMAP3-like” boards.
