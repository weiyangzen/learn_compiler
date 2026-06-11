# Research: sources/bpf-next/drivers/thermal/samsung/Makefile

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/samsung/Makefile`
- Purpose/integration: Builds `exynos_thermal.o` from `exynos_tmu.o` when `CONFIG_EXYNOS_THERMAL=y/m`.
- Key points/risks/study: There is a single translation unit backing the Samsung thermal driver in this subset; no split per-SoC object layout here. Study note: all SoC specialization is handled inside `exynos_tmu.c`, not the build system.
