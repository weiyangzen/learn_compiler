# Research: sources/bpf-next/drivers/input/misc/twl4030-pwrbutton.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/twl4030-pwrbutton.c`
TWL4030/TWL6030 power-button driver using chip-specific status-register locations from `struct twl_pwrbutton_chipdata`. `powerbutton_irq()` reads PM master state over the TWL I2C helper, emits `KEY_POWER`, and wakes the system; TWL6030 additionally requires manual unmasking/masking of interrupt lines in probe/remove. Dependencies are TWL MFD helpers, OF match data, platform IRQ, and device properties. Integration role is straightforward PMIC button handling, with the main distinction being the explicit interrupt-mask management for TWL6030.
