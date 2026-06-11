# Research: sources/bpf-next/arch/arm/mach-s3c/init.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/init.c`
Implements CPU-table lookup/dispatch, legacy UART device population, and ATAGS-era arch init that invokes SoC-specific init then registers UART devices. Important symbols are `s3c_init_cpu()`, `s3c24xx_init_uartdevs()`, and `s3c_arch_init()`; the main risk is the legacy/DT split, since many paths intentionally no-op when DT is populated.
