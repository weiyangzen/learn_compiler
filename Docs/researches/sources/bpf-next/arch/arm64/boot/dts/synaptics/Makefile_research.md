# Research: sources/bpf-next/arch/arm64/boot/dts/synaptics/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/synaptics/Makefile`
Purpose: Synaptics Berlin family DTB manifest. It builds two Berlin4CT targets under `CONFIG_ARCH_BERLIN`.

Important symbols/configuration: board split between `dmp` and `stb`. Integration is standard Kbuild.

Risks/study notes: low complexity. The “SoC Family” comment is the only grouping metadata.
