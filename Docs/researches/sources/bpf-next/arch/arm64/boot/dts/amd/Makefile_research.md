# Research: sources/bpf-next/arch/arm64/boot/dts/amd/Makefile

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/amd/Makefile`
Purpose: AMD/Pensando/Seattle DTB manifest. Key integration is config split between `CONFIG_ARCH_PENSANDO` and `CONFIG_ARCH_SEATTLE`; risks are low, but this file is where support coverage for those platforms is surfaced to the build.
