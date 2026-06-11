# Research: sources/bpf-next/arch/arm/mach-pxa/Kconfig

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/Kconfig`
Purpose: Kconfig entrypoint for legacy PXA2xx/PXA3xx ARM machine support. Key symbols/config: `ARCH_PXA` selects common clock/GPIO/platform layers; DT-only configs are `MACH_PXA25X_DT`, `MACH_PXA27X_DT`, `MACH_PXA3XX_DT`; legacy ATAGS board support includes `ARCH_GUMSTIX`, Sharp Zaurus options, and CPU family selectors `PXA25x`, `PXA27x`, `PXA3xx`, `CPU_PXA300/310/320`. Dependencies/integration: this file gates which board files and SoC objects the `Makefile` later links. Risks/study notes: build behavior differs sharply between DT and ATAGS paths; board-file ordering is explicitly tied to `Makefile` order.
