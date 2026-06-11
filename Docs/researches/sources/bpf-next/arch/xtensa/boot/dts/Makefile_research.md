# Research: sources/bpf-next/arch/xtensa/boot/dts/Makefile

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/boot/dts/Makefile`
Purpose: Xtensa DTB build selection.
Key pieces: `dtb-$(CONFIG_OF)` builds the configured builtin DTB; wildcard list supports `CONFIG_OF_ALL_DTBS` style testing.
Integration/risk/study: simple but shows DTB naming is driven directly by `CONFIG_BUILTIN_DTB_NAME`.
