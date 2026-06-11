# Research: sources/bpf-next/arch/arm64/boot/dts/tesla/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/tesla/Makefile`
Purpose: Tesla FSD DTB build manifest. It currently exposes only `fsd-evb.dtb` under `CONFIG_ARCH_TESLA_FSD`.

Important symbols/configuration: one continued assignment with a single target. Integration is standard.

Risks/study notes: minimal; this is effectively a build hook for the Tesla-specific DTS subtree.
