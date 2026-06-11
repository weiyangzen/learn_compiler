# Research: sources/bpf-next/arch/arm/mach-pxa/spitz_pm.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/spitz_pm.c`
Provides Spitz-family machine-specific charger implementation and registers a `"sharpsl-pm"` platform device populated with `spitz_pm_machinfo`. Important symbols are the GPIO-driven `spitz_charge()`/`spitz_discharge*()`/`spitz_presuspend()` logic, `spitzpm_read_devdata()` MAX1111 routing, and charge threshold constants; risks are suspend-path register programming, the green-LED load hack for voltage measurement, and heavy reliance on active-low GPIO semantics.
