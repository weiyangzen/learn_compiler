# Research: sources/bpf-next/arch/arm/mach-omap2/smartreflex-class3.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/smartreflex-class3.c`
- Purpose: SmartReflex class 3 policy glue that wires SmartReflex enable/disable/configure callbacks to VP and voltage-domain services.
- Important symbols: `sr_class3_enable()`, `sr_class3_disable()`, `sr_class3_configure()`, and registered `class3_data`.
- Dependencies/integration: depends on SmartReflex core APIs (`sr_enable`, `sr_disable_errgen`, `sr_register_class`) and voltage-domain/VP helpers (`voltdm_get_voltage`, `omap_vp_enable`, `voltdm_reset`).
- Risks/study notes: enable path refuses to proceed when current voltage is unknown, which prevents blind hardware programming. The class is registered via `omap_late_initcall`, so it is OMAP-gated by the helper macro in `soc.h`.
