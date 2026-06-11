# Research: sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/Makefile

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/Makefile`
- Purpose: object list for the Exynos G-Scaler driver.
- Important symbols/configuration: `exynos-gsc-objs := gsc-core.o gsc-m2m.o gsc-regs.o`, exported as `obj-$(CONFIG_VIDEO_SAMSUNG_EXYNOS_GSC) += exynos-gsc.o`.
- Dependencies/integration: turns the driver into a single composite object when the Kconfig symbol is enabled.
- Risks/study notes: visible code here only shows `gsc-core.o`; mem2mem and register programming details are split into the other objects.
