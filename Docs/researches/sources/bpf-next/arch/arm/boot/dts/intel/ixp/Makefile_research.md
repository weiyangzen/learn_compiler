# Research: sources/bpf-next/arch/arm/boot/dts/intel/ixp/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/intel/ixp/Makefile`
- Purpose: declares Intel IXP42x/43x/46x board DTBs.
- Important symbols/config: one `dtb-$(CONFIG_ARCH_IXP4XX)` list with routers, NAS devices, and Intel/Gateworks reference boards.
- Dependencies/integration: all targets hang off `CONFIG_ARCH_IXP4XX`.
- Risks/study notes: plain manifest; no special DTC flags.
