# Research: sources/bpf-next/drivers/irqchip/irq-imx-intmux.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-imx-intmux.c`
- Purpose: i.MX INTMUX driver that multiplexes up to 8 groups of 32 input interrupts into separate output IRQs/channels.
- Important symbols: `intmux_data`, per-channel `intmux_irqchip_data`, `CHANIER/CHANIPR`, `imx_intmux_irq_handler()`, per-channel linear domains, and runtime PM save/restore of channel enable registers.
- Dependencies/integration: platform driver with `ipg` clock, chained handlers per output IRQ, PM runtime, and per-channel domain `.select()` using the second DT cell.
- Risks/study notes: each channel gets its own domain on the same fwnode, so correct `.select()` behavior is essential; probe failure cleanup is shallow once domains are created. Study this file for a clean “fan-in mux” design with one domain per output channel.
