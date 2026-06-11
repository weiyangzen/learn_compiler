# Research: sources/bpf-next/arch/arm64/boot/dts/marvell/Makefile

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/marvell/Makefile`
- Purpose: Kbuild manifest for Marvell ARM64 DTS targets plus delegation into a subdirectory.
- Important symbols/configuration: `CONFIG_ARCH_MVEBU` gates a large board list spanning Armada 37xx/70xx/80xx, CN913x, AC5, and ClearFog variants; `subdir-y += mmp` descends into the Marvell MMP subtree.
- Dependencies/integration role: central build entry for Marvell DTBs; Kbuild also recurses into `marvell/mmp` regardless of the `CONFIG_ARCH_MVEBU` DTB list.
- Risks/study notes: board naming is dense and variant-heavy (`-A/-B`, `-emmc`, `-ultra`, `-singleshot`), so review diffs carefully for accidental duplication or omission; subdir recursion is easy to miss if only scanning the dtb lines.
