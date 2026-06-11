# Research: sources/bpf-next/arch/arc/boot/dts/Makefile

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/boot/dts/Makefile`
Selects the built-in ARC DTB from `CONFIG_BUILTIN_DTB_NAME`, supports `CONFIG_OF_ALL_DTBS` wildcard enumeration, and adds board-specific DTC padding for `hsdk`. Integration is devicetree packaging. Risk is low; padding hint matters for image layout.
