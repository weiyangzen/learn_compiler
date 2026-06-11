# Research: sources/bpf-next/drivers/mfd/arizona-irq.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/arizona-irq.c`
- Purpose: shared interrupt infrastructure for Arizona devices, layering a primary IRQ thread over one or two regmap-irq domains.
- Important symbols: `arizona_request_irq()/free_irq()/set_irq_wake()`, primary thread `arizona_irq_thread()`, domain map helpers, `arizona_irq_init()`/`arizona_irq_exit()`, `ARIZONA_AOD_IRQ_INDEX` and `ARIZONA_MAIN_IRQ_INDEX`.
- Dependencies/config: chip-specific `regmap_irq_chip` descriptors from `arizona.h`, runtime PM during IRQ handling, optional legacy GPIO polling path under `CONFIG_GPIOLIB_LEGACY`.
- Integration role: selects proper IRQ tables by chip type/revision, creates a small virtual IRQ domain, attaches regmap IRQ chips for AOD and main interrupts, requests the physical IRQ, and exposes stable helper APIs to subdrivers/core.
- Risks: teardown unconditionally tries to delete both AOD and main mappings/chips; correctness depends on regmap IRQ descriptors matching silicon revision; IRQ polarity defaults are derived from parent controller and can be corrected only partially.
- Study notes: the two-level design matters: the physical IRQ only wakes the core thread, and child handlers use mapped nested IRQs from regmap-irq.
