# Research: sources/bpf-next/drivers/thermal/samsung/Kconfig

Source group: `group-003366-96db6c9adcd2`
Grouped report: `Docs/researches/groups/group-003366-96db6c9adcd2_research.md`

## `sources/bpf-next/drivers/thermal/samsung/Kconfig`
- Purpose/integration: Declares `CONFIG_EXYNOS_THERMAL` as the build gate for Samsung Exynos TMU support; depends on `THERMAL_OF` and `HAS_IOMEM`.
- Key points/risks/study: Help text makes clear this is the umbrella Exynos core TMU driver using DT thermal APIs; no subordinate options here. Risk is configuration-only: if DT thermal support is absent, the driver cannot build.
