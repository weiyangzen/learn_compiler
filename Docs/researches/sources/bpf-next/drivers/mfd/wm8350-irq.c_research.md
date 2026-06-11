# Research: sources/bpf-next/drivers/mfd/wm8350-irq.c

Source group: `group-002298-5c39d5f5ee8e`
Grouped report: `Docs/researches/groups/group-002298-5c39d5f5ee8e_research.md`

## `sources/bpf-next/drivers/mfd/wm8350-irq.c`
- Purpose: nested IRQ controller for WM8350-family PMICs.
- Important symbols/config: `wm8350_irqs[]` maps logical IRQs to primary top-level bits, secondary status-register offsets, masks, and an unused `primary_only` field; `wm8350_irq()` is a threaded parent handler that reads clear-on-read status registers and dispatches nested IRQs with `handle_nested_irq()`; `wm8350_irq_chip` provides simple mask/unmask operations backed by cached mask registers; `wm8350_irq_init()` allocates a contiguous IRQ range, sets IRQ polarity from pdata, registers nested descriptors, requests the parent IRQ, and unmasks top-level interrupts.
- Dependencies/integration: used by `wm8350_device_init()` and by subdevices through `irq_base + offset` numbering; interacts with `wm8350_regmap` access semantics because the status registers are clear-on-read.
- Risks: the code uses legacy allocated IRQ descriptors only, with no irqdomain abstraction; `primary_only` is defined in the table but not used in visible dispatch; descriptor cleanup is not shown in `wm8350_irq_exit()`; if IRQ descriptor allocation fails, init degrades to warning/`0` rather than a hard failure.
- Study notes: top-level interrupts are explicitly masked before setup, then sub-masks are read back after writing `0xFFFF` because some bits are unwritable.
