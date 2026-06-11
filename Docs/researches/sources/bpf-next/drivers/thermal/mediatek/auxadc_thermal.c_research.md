# Research: sources/bpf-next/drivers/thermal/mediatek/auxadc_thermal.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/mediatek/auxadc_thermal.c`
Large MediaTek AUXADC-based thermal driver family covering multiple SoCs via per-chip `mtk_thermal_data` tables, efuse calibration extraction, bank/controller programming, and a single OF thermal zone that reports the maximum bank temperature. Important symbols are the SoC config tables, `raw_to_mcelsius_v1/v2/v3()`, `mtk_thermal_init_bank()`, `mtk_thermal_get_calibration_data()`, and the AUXADC/APMIXED register plumbing; dependencies include DT phandles to `mediatek,auxadc` and `mediatek,apmixedsys`, clocks, reset, nvmem, and thermal hwmon, with main risks around silent fallback to default calibration values, bank-switch synchronization, and manual `of_iomap()` mappings that are not obviously paired with explicit unmap paths.
