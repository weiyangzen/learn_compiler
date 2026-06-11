# Research: sources/bpf-next/drivers/irqchip/irq-imx-irqsteer.c

Source group: `group-002059-8cbe28597806`
Grouped report: `Docs/researches/groups/group-002059-8cbe28597806_research.md`

## `sources/bpf-next/drivers/irqchip/irq-imx-irqsteer.c`
- Purpose: i.MX/NXP IRQSTEER driver that routes large interrupt banks into multiple output IRQs.
- Important symbols: `irqsteer_data`, `CHANMASK/CHANSTATUS/CHANCTRL`, `imx_irqsteer_irq_handler()`, `imx_irqsteer_get_hwirq_base()`, and PM save/restore helpers.
- Dependencies/integration: platform driver, `ipg` clock, PM runtime-backed bus locking in the irqchip, OF properties `fsl,num-irqs` and `fsl,channel`, and optional `IRQSTEER_QUIRK_NO_CHANCTRL`.
- Risks/study notes: `reg_num` is computed with truncating division by 32, so non-multiple-of-32 inputs would be suspicious; in the chained handler, the `hwirq < 0` error path returns without `chained_irq_exit()`, which looks like a real bug. The handler processes outputs in 64-input chunks backed by two 32-bit status registers.
