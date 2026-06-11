# Research: sources/bpf-next/include/linux/irqchip/arm-gic-v3.h

Source group: `group-003767-4135cc9ed5a5`
Grouped report: `Docs/researches/groups/group-003767-4135cc9ed5a5_research.md`

## `sources/bpf-next/include/linux/irqchip/arm-gic-v3.h`
Purpose: large register/bitfield definition header for ARM GICv3/v4 distributor, redistributor, ITS, and CPU interface programming, plus a small amount of shared runtime state. Important symbols: hundreds of `GICD_*`, `GICR_*`, `GITS_*`, `ICC_*` macros; `struct rdists`; init hooks like `its_init()`, `mbi_init()`, and `gic_enable_sre()`. Dependencies: architecture-specific system-register helpers from `asm/arch_gicv3.h`, irqdomains, fwnodes, percpu state, and page/cpumask infrastructure. Risks/study notes: this file is ABI/hardware-facing, so bitfield correctness is the main concern; study should focus on grouping by block (Distributor, Redistributor, ITS, CPU IF) rather than memorizing macros flatly.
