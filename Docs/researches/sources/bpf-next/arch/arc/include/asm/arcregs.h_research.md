# Research: sources/bpf-next/arch/arc/include/asm/arcregs.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/arcregs.h`
Large catalog of ARC auxiliary register numbers, status/ECR bit definitions, and build-configuration register layouts. It also defines many bitfield structs (`bcr_*`) that decode hardware capability registers and helpers `is_isa_arcv2()` / `is_isa_arcompact()`. Dependencies include `soc/arc/arc_aux.h` and timers headers. Risks: endian-sensitive bitfields and one typo in the closing comment guard (`__ASEMBLY__`) suggest this file must be read carefully, especially when used from mixed C/asm code.
