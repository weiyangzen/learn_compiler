# Research: sources/bpf-next/arch/arm/boot/dts/samsung/Makefile

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/samsung/Makefile`
- Purpose: Build manifest for Samsung ARM DTBs, organized by SoC family Kconfig symbols.
- Important symbols/configuration: Separate `dtb-$(CONFIG_ARCH_EXYNOS3)`, `...EXYNOS4`, `...EXYNOS5`, `...S3C64XX`, and `...S5PV210` lists.
- Dependencies: Standard DT build rules and the corresponding Samsung architecture config options.
- Integration role: Family-level split lets the build include only relevant board sets for the selected Samsung architecture.
- Risks and study notes: Compared with flatter manifests, this one better mirrors hardware families. The main maintenance risk is placing a board under the wrong family symbol, which would hide it for the correct kernel configuration.
