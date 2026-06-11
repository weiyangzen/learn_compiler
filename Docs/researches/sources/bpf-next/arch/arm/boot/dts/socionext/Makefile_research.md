# Research: sources/bpf-next/arch/arm/boot/dts/socionext/Makefile

Source group: `group-000690-de23b8b082c2`
Grouped report: `Docs/researches/groups/group-000690-de23b8b082c2_research.md`

## `sources/bpf-next/arch/arm/boot/dts/socionext/Makefile`
- Purpose: Build manifest for Socionext Milbeaut and UniPhier ARM DTBs.
- Important symbols/configuration: Splits outputs between `CONFIG_ARCH_MILBEAUT` and `CONFIG_ARCH_UNIPHIER`; UniPhier uses a multi-line board list while Milbeaut currently emits one DTB.
- Dependencies: Standard DT build-system variable collection.
- Integration role: Connects family-level Kconfig selection to the set of board DTB outputs.
- Risks and study notes: The family split is straightforward. Because UniPhier and Milbeaut coexist in one directory subtree, the config split is what prevents cross-family overbuilds.
