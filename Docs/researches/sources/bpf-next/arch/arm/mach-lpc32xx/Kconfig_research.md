# Research: sources/bpf-next/arch/arm/mach-lpc32xx/Kconfig

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-lpc32xx/Kconfig`
- Declares `ARCH_LPC32XX` for ARM926-based LPC32xx. It selects AMBA, its timer clocksource, GPIO, and optional DMAMUX support for PL08X.
- Study note: this is a little-endian, `ARCH_MULTI_V5` platform with non-DT legacy pieces still visible below.
