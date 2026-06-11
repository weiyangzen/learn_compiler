# Research: sources/bpf-next/arch/arm/boot/dts/cirrus/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/cirrus/Makefile`
- Purpose: declares CLPS711X and EP93XX DTBs.
- Important symbols/config: duplicated `ep7211-edb7211.dtb` under `CONFIG_ARCH_CLPS711X`; EP93XX list includes `ep93xx-edb9302.dtb`, `ep93xx-bk3.dtb`, `ep93xx-ts7250.dtb`.
- Dependencies/integration: split by `CONFIG_ARCH_CLPS711X` and `CONFIG_ARCH_EP93XX`.
- Risks/study notes: visible duplicate CLPS711X entry is likely redundant.
