# Research: sources/bpf-next/arch/arm64/boot/dts/exynos/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/exynos/Makefile`
Purpose: Samsung Exynos DT manifest root with both direct board DTBs and delegated subtrees. It uses `subdir-y += axis` and `subdir-y += google` plus a mixed list of Exynos and ExynosAuto boards under `CONFIG_ARCH_EXYNOS`; study note is that vendor-family and product-family layering happens here.
