# Research: sources/bpf-next/arch/arm/mach-pxa/sleep.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/sleep.S`
Provides low-level PXA suspend entry for PXA25x/PXA27x/PXA3xx, including clock/refresh register manipulation, errata workarounds, SDRAM self-refresh entry, and final `PWRMODE` transition loops. Its critical dependencies are `smemc.h`, `pxa2xx-regs.h`, CPU-specific `CONFIG_PXA*` guards, and physical address 0 access assumptions; risks are extremely hardware-coupled timing/ordering requirements where instruction reordering or wrong register values can brick suspend/resume.
