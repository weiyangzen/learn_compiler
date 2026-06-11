# Research: sources/bpf-next/arch/arm/mach-omap2/omap_twl.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_twl.c`
Purpose: registers TWL4030/TWL6030 PMIC characteristics with OMAP voltage domains and provides VSEL↔microvolt conversions. Important symbols are the conversion helpers (`twl4030_*`, `twl6030_*`), cached efuse-derived `smps_offset`, the `omap_voltdm_pmic` descriptors for OMAP3/4 domains, and init entry points `omap3_twl_init()` / `omap4_twl_init()`. Dependencies include TWL I2C access, voltage-domain lookup/registration, SoC detection, and DT probing for CPCAP exclusion; integration role is late PM initialization so voltage scaling and SmartReflex know PMIC timing/register semantics. Risks: global `is_offset_valid`/`smps_offset` cache is unsynchronized but probably boot-time-only, 1.35V is hardcoded as a special case, and failed `twl_i2c_read_u8()` results are ignored.
