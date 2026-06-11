# Research: sources/bpf-next/arch/arm/mach-sti/Kconfig

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sti/Kconfig`
- Purpose: Kconfig entry for STMicroelectronics STi consumer-electronics SoCs.
- Important symbols/config: `ARCH_STI` selects GIC, global timer, ST IRQ chip, pinctrl, reset-controller support, and multiple ARM errata; `SOC_STIH407` adds STiH407-family enablement and selects `STIH407_RESET`.
- Dependencies/integration: gated by `ARCH_MULTI_V7`; intended for DT-only discovery per help text.
- Risks/study notes: most behavior is compile-time selection only; runtime platform logic lives in `board-dt.c` and SMP code.
