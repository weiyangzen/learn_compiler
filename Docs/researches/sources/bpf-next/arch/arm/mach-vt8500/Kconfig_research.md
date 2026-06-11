# Research: sources/bpf-next/arch/arm/mach-vt8500/Kconfig

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-vt8500/Kconfig`
- Purpose: Kconfig entries for VIA/WonderMedia VT8500-family ARM SoCs.
- Important symbols/config: hidden `ARCH_VT8500` selects GPIO, timer, pinctrl; user-facing `ARCH_WM8505`, `ARCH_WM8750`, and `ARCH_WM8850` target ARMv5/v6/v7 families.
- Dependencies/integration: compile-time family selection only; runtime support is unified in `vt8500.c`.
- Risks/study notes: broad compatibility implies runtime code must handle legacy fallbacks.
