# Research: sources/bpf-next/arch/arm64/boot/dts/exynos/exynos-pinctrl.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/exynos/exynos-pinctrl.h`
Purpose: generic Samsung Exynos pinctrl binding constants shared across multiple Exynos families. Important symbols are pull modes, power-down behaviors, family-specific drive-strength tables (`EXYNOS5420_*`, `EXYNOS5433_*`, `EXYNOS7_*`, `EXYNOS850_*`) and generic mux values; risk is choosing the wrong family-specific drive model for a board DTS.
