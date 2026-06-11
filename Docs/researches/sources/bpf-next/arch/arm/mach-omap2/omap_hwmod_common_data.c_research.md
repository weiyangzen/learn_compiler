# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_common_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_common_data.c`
Purpose: defines reusable `sysc_regbits` layouts and a few common device-attribute structures shared by many hwmod data files. Important symbols are `omap_hwmod_sysc_type1/2/3`, special-case field maps like `omap3_sham_sysc_fields`, `omap3xxx_aes_sysc_fields`, and the display attribute `omap2_3_dss_dispc_dev_attr`. Dependencies are minimal: `ti-sysc` register-bit definitions and `omap_hwmod.h`; integration role is as a central constant table consumed by SoC-specific hwmod descriptions. Risk/study note: this file contains only field mappings, so bugs here fan out widely across many devices; verify each custom layout against the corresponding IP block’s sysconfig register definition.
