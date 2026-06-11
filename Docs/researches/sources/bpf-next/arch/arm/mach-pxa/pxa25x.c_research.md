# Research: sources/bpf-next/arch/arm/mach-pxa/pxa25x.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa25x.c`
Purpose: PXA25x SoC bring-up, IRQ/wakeup policy, PM backend, map-io, DMA slave mapping, and legacy device registration. Key symbols/config: `pxa25x_cpu_pm_fns`, `pxa25x_set_wake()`, `pxa25x_init_irq()`, `pxa25x_map_io()`, `pxa25x_devices[]`, and `pxa25x_dma_pdata`; DT irq hookup is via `IRQCHIP_DECLARE`. Dependencies/integration: ties together `devices.c`, `irq.c`, `mfp-pxa2xx.c`, watchdog registration, and non-DT platform-device creation in a `postcore_initcall`. Risks/study notes: wake support is narrow (GPIO0-15 plus RTC alarm); map-io depends on SMEMC base macros defined elsewhere; device registration is skipped entirely once DT is populated.
