# Research: sources/bpf-next/arch/arm/mach-omap2/prm7xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm7xx.h`
- Purpose: DRA7xx PRM layout definitions.
- Important symbols: `DRA7XX_PRM_BASE`, many instance offsets (`DSP1`, `IPU`, `EVE*`, `RTC`, `VPE`), and `DRA7XX_CM_CLKSEL_SYS`.
- Dependencies/integration: used by DRA7 init data and generic OMAP4-style PRM access infrastructure.
- Risks/study notes: some instance offsets are non-round values (`COREAON_INST`, `WKUPAON_INST`), so assuming simple 0x100 spacing would be wrong.
