# Research: sources/bpf-next/arch/arm64/boot/dts/marvell/mmp/Makefile

Source group: `group-000723-9ea3714c19d9`
Grouped report: `Docs/researches/groups/group-000723-9ea3714c19d9_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/marvell/mmp/Makefile`
- Purpose: subordinate Kbuild manifest for the Marvell MMP DTS subtree.
- Important symbols/configuration: `CONFIG_ARCH_MMP` currently builds a single DTB, `pxa1908-samsung-coreprimevelte.dtb`.
- Dependencies/integration role: included via `subdir-y += mmp` from the parent Marvell Makefile and only emits targets when `CONFIG_ARCH_MMP` is enabled.
- Risks/study notes: tiny file, but it shows Marvell DTS build coverage is split across architecture families rather than one monolithic config.
