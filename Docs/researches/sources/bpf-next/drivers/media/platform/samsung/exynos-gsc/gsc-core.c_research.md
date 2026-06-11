# Research: sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-core.c

Source group: `group-002209-462b839c40ee`
Grouped report: `Docs/researches/groups/group-002209-462b839c40ee_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos-gsc/gsc-core.c`
- Purpose: main implementation for Samsung Exynos G-Scaler M2M driver: format tables, crop/scale validation, address preparation, control handling, IRQ/PM logic, SoC variant data, and probe/remove.
- Important symbols: `gsc_formats[]` enumerates supported pixel formats and plane layouts; helper families include format lookup (`find_fmt()`), scaling math (`gsc_cal_prescaler_ratio()`, `gsc_set_scaler_info()`), crop/selection validation, control setup (`gsc_ctrls_create()`), and address derivation (`gsc_prepare_addr()`); bottom-of-file tables describe per-SoC limits and clocks.
- Dependencies/integration: works with V4L2 mem2mem and vb2 DMA-contig, hardware helpers declared in `gsc-core.h`/`gsc-regs.h`, and device-tree match data via `exynos_gsc_match`; `gsc_register_m2m_device()`/`gsc_unregister_m2m_device()` are the external M2M integration points.
- Risks/study notes: many constraints are encoded as hard-coded format/variant tables, so capability changes require synchronized edits across tables and validation helpers; suspend/resume coordinates with in-flight M2M jobs through state bits and waitqueues, which is the key concurrency path to study.
