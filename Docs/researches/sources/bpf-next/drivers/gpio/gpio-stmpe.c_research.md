# Research: sources/bpf-next/drivers/gpio/gpio-stmpe.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-stmpe.c`
- Purpose: GPIO expander driver for STMPE MFD chips, including GPIO direction/value control, alternate-function claiming, threaded parent IRQ handling, and extensive part-number-specific quirks.
- Important symbols/config: `stmpe_gpio`, cached IRQ-control shadows `regs/oldregs` for RE/FE/IE, `norequest_mask`, `template_chip`, `stmpe_gpio_irq_sync_unlock()`, `stmpe_dbg_show()`.
- Dependencies/integration: runs as a child platform device of the STMPE MFD, uses `stmpe_{reg_read,reg_write,block_read,set_bits,set_altfunc,enable,disable}`, optional parent IRQ from platform resources.
- Risks: variant matrix is the main complexity: some parts lack rising/falling-edge registers, some clear IRQ status on read, and STMPE1600 requires extra GPMR reads to make GPIO IRQs work; IRQ state is only pushed to hardware at bus-sync-unlock time.
- Study notes: `st,norequest-mask` both rejects GPIO requests and trims the valid IRQ mask; output set/clear may share a single register on some variants, handled by `stmpe_gpio_set()`.
