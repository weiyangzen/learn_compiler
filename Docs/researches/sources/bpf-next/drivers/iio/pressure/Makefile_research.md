# Research: sources/bpf-next/drivers/iio/pressure/Makefile

Source group: `group-001959-8afc646a1403`
Grouped report: `Docs/researches/groups/group-001959-8afc646a1403_research.md`

## `sources/bpf-next/drivers/iio/pressure/Makefile`
Purpose: object-to-Kconfig wiring for pressure drivers in alphabetical order. Important symbols/config: simple modules map 1:1 (`obj-$(CONFIG_DPS310) += dps310.o`), while shared-core families are composite (`bmp280-objs := bmp280-core.o bmp280-regmap.o`, `st_pressure-y := st_pressure_core.o` plus optional buffer object). Integration role: reflects the architectural split between transport wrappers and reusable family cores introduced in Kconfig. Risks/study notes: module naming and composition must stay synchronized with hidden core symbols in Kconfig; `bmp280` and `st_pressure` are the main multi-object link targets to keep in mind.
