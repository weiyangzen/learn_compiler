# Research: sources/bpf-next/drivers/gpio/gpio-xilinx.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-xilinx.c`
- Purpose: driver for Xilinx xps/axi_gpio IP blocks, supporting one or two 32-bit channels, runtime PM/clock gating, and bank-wide interrupt demultiplexing.
- Important symbols/config: `map` bitmap translates logical GPIO numbering onto implemented hardware bits; `state` and `dir` are software shadows restored by `xgpio_save_regs()`; interrupt edge selection is software-emulated per pin using `last_irq_read`, `rising_edge`, and `falling_edge`.
- Dependencies: platform MMIO, optional clock, runtime PM, generic chained IRQ infrastructure, DT properties such as `xlnx,is-dual`, `xlnx,gpio-width`, `xlnx,dout-default`, `xlnx,tri-default`.
- Integration role: probe derives channel widths/defaults from firmware, initializes shadows, enables PM/clock, writes initial state/dir, optionally configures IP interrupt registers, then registers the gpiochip and irqchip.
- Risks/study notes: hardware only reports channel-level change interrupts, so per-pin edge semantics are reconstructed in software by comparing current data against `last_irq_read`; only rising/falling/both edge are supported, not level IRQs; suspend/resume behavior depends on wake configuration and runtime PM state.
