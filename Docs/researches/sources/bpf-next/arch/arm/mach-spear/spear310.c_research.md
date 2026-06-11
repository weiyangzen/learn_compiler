# Research: sources/bpf-next/arch/arm/mach-spear/spear310.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-spear/spear310.c`
SPEAr310 machine file extending the SPEAr300 pattern with more UART DMA channels and per-UART `amba_pl011_data` wired through auxdata. It integrates PL080 DMA muxing with five extra UART instances; main risk is correctness of the static signal/mux assignment table, since collisions would only surface at runtime.
