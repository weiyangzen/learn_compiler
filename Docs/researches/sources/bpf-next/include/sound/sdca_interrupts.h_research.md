# Research: sources/bpf-next/include/sound/sdca_interrupts.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sdca_interrupts.h`
- Purpose: SDCA interrupt bookkeeping and population API on top of regmap IRQ support.
- Important symbols/config: `SDCA_MAX_INTERRUPTS` is `31` because the top bit is reserved; `struct sdca_interrupt` stores per-line metadata including device/function regmaps, owning component/function/entity/control, private data, and allocated IRQ number; `struct sdca_interrupt_info` owns the `regmap_irq_chip`, `irq_data`, fixed interrupt array, and `irq_lock`.
- Dependencies/integration/risk: depends on `linux/interrupt.h`, `linux/mutex.h`, and `linux/regmap.h`; integrates function parsing output with ASoC components and early/runtime IRQ population via `sdca_irq_populate_early()`, `sdca_irq_populate()`, enable/disable, and cleanup helpers. Risk centers on shared mutable interrupt metadata across functions, so lock discipline and correct early-vs-late population order matter.
