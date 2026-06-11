# Research: sources/bpf-next/arch/arm/boot/dts/broadcom/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/dts/broadcom/Makefile`
- Purpose: board manifest for multiple Broadcom ARM families, with overlay support for Raspberry Pi-class boards.
- Important symbols/config: many `dtb-$(CONFIG_ARCH_*)` lists; `DTC_FLAGS_* := -@` enables overlay symbol export for BCM283x/BCM2711 Raspberry Pi DTBs.
- Dependencies/integration: split across `CONFIG_ARCH_BCM2835`, `CONFIG_ARCH_BCMBCA`, `CONFIG_ARCH_BCM_5301X`, `CONFIG_ARCH_BCM_*` family symbols.
- Risks/study notes: overlay flags are ABI-relevant for downstream overlay users; otherwise this is a normal Kbuild board registry.
