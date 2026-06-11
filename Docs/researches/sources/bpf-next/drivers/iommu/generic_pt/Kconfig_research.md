# Research: sources/bpf-next/drivers/iommu/generic_pt/Kconfig

Source group: `group-002049-f70832d58518`
Grouped report: `Docs/researches/groups/group-002049-f70832d58518_research.md`

## `sources/bpf-next/drivers/iommu/generic_pt/Kconfig`
Purpose: Kconfig surface for the new generic radix page-table library and its IOMMU-facing implementations. Important configuration knobs are `GENERIC_PT`, `DEBUG_GENERIC_PT`, `IOMMU_PT`, the per-format backends (`AMDV1`, `VTDSS`, `RISCV64`, `X86_64`), and `IOMMU_PT_KUNIT_TEST`. Integration role: other IOMMU drivers select these symbols to reuse a shared page-table engine instead of duplicating format-specific walkers/mappers. Study note: `DEBUG_GENERIC_PT` materially changes coverage and feature validation, and the KUnit target is designed to build against all enabled formats.
