# Research: sources/bpf-next/drivers/input/misc/tps65219-pwrbutton.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/tps65219-pwrbutton.c`
TPS65219 pushbutton driver using separate push/release IRQs and additional PMIC configuration on probe/remove. Core behavior is simple input reporting in `tps65219_pb_push_irq()` / `_release_irq()`, while probe also unmasks pushbutton interrupts and reconfigures the multifunction pin to pushbutton mode via `regmap_*bits()`. Dependencies are parent `struct tps65219`, platform IRQs, and MFD register definitions. Integration role is broader than plain input because it mutates PMIC mask/MFP state; note the remove path only re-masks interrupts and does not undo MFP pin-mode configuration.
