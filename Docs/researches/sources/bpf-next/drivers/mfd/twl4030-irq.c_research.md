# Research: sources/bpf-next/drivers/mfd/twl4030-irq.c

Source group: `group-002296-93dc5b7ee173`
Grouped report: `Docs/researches/groups/group-002296-93dc5b7ee173_research.md`

## `sources/bpf-next/drivers/mfd/twl4030-irq.c`
- Purpose: custom nested IRQ implementation for TWL4030/TWL5031, modeling the PIH first-stage interrupt fan-in and multiple SIH second-stage interrupt blocks.
- Important symbols/config: `struct sih` describes each secondary interrupt handler bank; `sih_modules_twl4030[]` and `sih_modules_twl5031[]` encode family-specific banks; `twl4030_init_sih_modules()`, `twl4030_sih_setup()`, `handle_twl4030_pih()`, and `handle_twl4030_sih()` form the control flow.
- Dependencies: parent TWL register helpers, legacy IRQ descriptor APIs, manual IRQ descriptor allocation, threaded IRQ handlers, internal header `twl-core.h`.
- Integration role: `twl4030_init_irq()` creates a legacy IRQ domain for PIH plus PWR IRQs, initializes SIH mask/control registers, sets up nested IRQ handlers, and binds the chip-level IRQ line to the PIH threaded handler.
- Risks: cleanup is incomplete (`twl4030_exit_irq()` explicitly says it cannot yet clean up IRQs); design depends on sleeping I2C access in threaded context; lots of table-driven register offsets make header/file synchronization critical.
- Study notes: this file is the best example in the set of a hand-rolled hierarchical IRQ design predating generic regmap-irq usage.
