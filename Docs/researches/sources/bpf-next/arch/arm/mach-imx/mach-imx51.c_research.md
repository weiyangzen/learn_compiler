# Research: sources/bpf-next/arch/arm/mach-imx/mach-imx51.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-imx/mach-imx51.c`
- Purpose: DT machine descriptor for i.MX51 with hidden MIPI HSC programming, M4IF QoS setup, SRC init, PMU debug enable, NEON fixup, and PM init.
- Important symbols: `imx51_ipu_mipi_setup()`, `imx51_m4if_setup()`, `imx51_dt_init()`, `imx51_init_late()`.
- Dependencies/integration/risk: notable because it programs undocumented/under-documented hardware blocks directly; the MIPI legacy-mode setup is called out as BSP-derived.
