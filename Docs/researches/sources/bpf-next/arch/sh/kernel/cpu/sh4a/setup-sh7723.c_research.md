# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7723.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/setup-sh7723.c`
SH7723 platform description with six serial ports (SCIF plus SCIFA), VPU/VEU UIO devices, CMT/TMU0/TMU1 timers, RTC, USB host, I2C, early device registration, L2 cache enable, and a large INTC map. Important symbols are `l2_cache_init()` writing `RAMCR`, `sh7723_devices[]`, and the interrupt tables mapping numerous multimedia and DMA sources. Dependencies are similar to SH7722 but without DMA-engine registration in this file. Risks are hard-coded L2 cache enable with no feature probing, dense IRQ tables, and UIO placeholder memory regions.
