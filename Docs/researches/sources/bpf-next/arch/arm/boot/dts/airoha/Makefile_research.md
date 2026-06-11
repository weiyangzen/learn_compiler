# Research: sources/bpf-next/arch/arm/boot/dts/airoha/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/airoha/Makefile`
- Purpose: declares the Airoha EN7523 evaluation board DTB.
- Important symbols/config: `dtb-$(CONFIG_ARCH_AIROHA) += en7523-evb.dtb`.
- Dependencies/integration: tied directly to `CONFIG_ARCH_AIROHA`.
- Risks/study notes: single-target mapping only.
