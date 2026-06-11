# Research: sources/bpf-next/arch/arm/mach-gemini/Kconfig

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-gemini/Kconfig`
- Purpose: build-time enablement for Cortina Gemini SoCs.
- Important symbols/config: `ARCH_GEMINI`; selects reset-controller, AMBA, Gemini clocks/pinctrl, FTINTC010 timer/IRQ/GPIO support, and power-reset drivers.
- Dependencies/integration/risk: small but signals this mach directory is DT-centric and relies on several SoC-specific drivers outside the directory.
