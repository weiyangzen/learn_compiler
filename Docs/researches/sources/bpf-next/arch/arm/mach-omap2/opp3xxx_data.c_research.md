# Research: sources/bpf-next/arch/arm/mach-omap2/opp3xxx_data.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/opp3xxx_data.c`
Purpose: OMAP3 voltage-domain fuse/voltage tables, not frequency tables. Important symbols are `omap34xx_vddmpu_volt_data`, `omap34xx_vddcore_volt_data`, `omap36xx_vddmpu_volt_data`, and `omap36xx_vddcore_volt_data`, each built with `VOLT_DATA_DEFINE` and terminated by a zero record. Dependencies are fuse register macros from `control.h`, helper macros from `omap_opp_data.h`, and PM headers; integration role is supplying per-OPP nominal voltages and SmartReflex tuning data to the voltage layer. Risk/study note: there is no registration logic here; correctness hinges on consumers interpreting the sentinel-terminated arrays properly.
