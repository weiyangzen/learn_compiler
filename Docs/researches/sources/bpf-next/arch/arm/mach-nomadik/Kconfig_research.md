# Research: sources/bpf-next/arch/arm/mach-nomadik/Kconfig

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-nomadik/Kconfig`
Purpose: platform Kconfig for ST-Ericsson Nomadik. Important symbols/config: `ARCH_NOMADIK`, board option `MACH_NOMADIK_8815NHK`, and hidden SoC symbol `NOMADIK_8815`; selects AMBA, VIC, MTU clocksource, GPIO, pinctrl, and optional I2C pieces for the NHK board. Integration role: compile-time entry for the small Nomadik machine subset. Risks/study notes: board support is still board-file based, not DT-only.
