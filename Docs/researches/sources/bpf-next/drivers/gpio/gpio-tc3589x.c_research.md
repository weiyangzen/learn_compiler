# Research: sources/bpf-next/drivers/gpio/gpio-tc3589x.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-tc3589x.c`
- Purpose: GPIO and nested IRQ driver for the Toshiba TC3589x MFD GPIO block.
- Important symbols/config: `template_chip`, per-bank cached interrupt-control arrays `regs`/`oldregs`, threaded parent IRQ handler `tc3589x_gpio_irq()`, pin config support for open-drain/open-source/push-pull.
- Dependencies/integration: depends on parent `struct tc3589x` MFD accessors (`reg_read`, `reg_write`, `block_read`, `set_bits`) and a platform IRQ.
- Risks/study notes: IRQ register writes in `irq_sync_unlock()` ignore write errors; cache sizes are fixed at 3 banks, so the visible implementation assumes a maximum 24 GPIO lines.
