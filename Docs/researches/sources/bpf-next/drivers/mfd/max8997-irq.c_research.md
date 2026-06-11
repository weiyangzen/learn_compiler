# Research: sources/bpf-next/drivers/mfd/max8997-irq.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/max8997-irq.c`
- Interrupt controller backend for MAX8997: `max8997_mask_reg[]` maps IRQ groups to mask registers, `max8997_irqs[]` maps logical IRQs to group/mask pairs, `max8997_irq_chip` exposes mask/unmask callbacks, and `max8997_irq_thread()` fans parent interrupt sources into nested child IRQs after reading PMIC, MUIC, GPIO, and flash status blocks.
- Integration depends on `struct max8997_dev` from `max8997-private.h` plus register helpers exported by `max8997.c`; it creates a linear IRQ domain in `max8997_irq_init()`. Risks/study notes: GPIO edge tracking looks suspicious because `max8997_irq_init()` assigns `gpio_status[i]` from the return code of `max8997_read_reg()` instead of the loaded `val`, and the threaded handler does not visibly refresh `gpio_status[]`, so GPIO interrupt detection may be wrong or repetitive.
