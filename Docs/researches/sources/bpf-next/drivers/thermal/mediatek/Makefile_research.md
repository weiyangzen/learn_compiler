# Research: sources/bpf-next/drivers/thermal/mediatek/Makefile

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/mediatek/Makefile`
Build glue that maps `CONFIG_MTK_SOC_THERMAL` to `auxadc_thermal.o` and `CONFIG_MTK_LVTS_THERMAL` to `lvts_thermal.o`. Study this mainly to understand which Kconfig symbols pull in which driver objects; there is no runtime logic here.
