# Research: sources/bpf-next/arch/arm/mach-axxia/Kconfig

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-axxia/Kconfig`
- Purpose and role: architecture enablement for LSI Axxia AXM55xx.
- Key symbols/config: `ARCH_AXXIA` depends on `ARCH_MULTI_V7 && ARM_LPAE`, selects AMBA/GIC/SP804/arch timer/syscon/ZONE_DMA.
- Dependencies, risks, study notes: notable constraint is mandatory DT boot and LPAE. SMP enablement is handled elsewhere via generic `CONFIG_SMP`.
