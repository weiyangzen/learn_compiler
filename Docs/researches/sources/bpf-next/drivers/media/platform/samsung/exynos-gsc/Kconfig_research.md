# Research: sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/Kconfig

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/Kconfig`
- Purpose: Kconfig entry for the Exynos G-Scaler mem2mem driver.
- Important symbols/configuration: `config VIDEO_SAMSUNG_EXYNOS_GSC`, dependencies on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and `ARCH_EXYNOS || COMPILE_TEST`, plus `select VIDEOBUF2_DMA_CONTIG` and `select V4L2_MEM2MEM_DEV`.
- Dependencies/integration: controls whether `drivers/media/platform/samsung/exynos-gsc/` is built; ties the driver to the V4L2 mem2mem and DMA-contig infrastructure it uses in code.
- Risks/study notes: no hidden options here; architecture gating is broad enough for compile testing off-Exynos.
