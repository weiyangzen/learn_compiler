# Research: sources/bpf-next/arch/arm/mach-omap2/pmic-cpcap.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/pmic-cpcap.c`
Purpose: alternate OMAP4 PMIC registration path for Motorola CPCAP-based devices, plus associated MAX8952 and FAN53550x voltage conversions. Important symbols are the VSEL conversion helpers, `omap_voltdm_pmic` descriptors (`omap_cpcap_core`, `omap_cpcap_iva`, `omap443x_max8952_mpu`, `omap4_fan_core`, `omap4_fan_iva`), `omap4_cpcap_init()`, and `cpcap_late_init()`. Dependencies are voltage-domain registration, DT compatibility checks for `"motorola,cpcap"` and board-specific compat strings, plus VC PMIC signaling setup. Risks: behavior forks by board compat at runtime, voltage ranges are clamped in helper functions, and late-init PMIC signaling changes only happen for certain OMAP44xx families.
