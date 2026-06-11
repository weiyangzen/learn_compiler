# Research: sources/bpf-next/drivers/gpio/gpio-xgs-iproc.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-xgs-iproc.c`
- Purpose: Broadcom iProc/XGS CCA GPIO controller driver with optional shared-parent interrupt support.
- Important symbols/config: generic MMIO gpiochip for DIN/DOUT/OUT_EN plus separate interrupt block registers (`INT_LEVEL`, `INT_EVENT`, masks, edge control); IRQ type determines whether a line is managed through level-mask or event-mask registers.
- Dependencies: `gpio_generic_chip`, shared IRQ request, spinlock-protected interrupt register updates, OF `ngpios` property.
- Integration role: probe initializes generic chip, optionally maps a second resource for the interrupt controller, enables the top-level GPIO interrupt bit in the CCA block, requests the shared parent IRQ, installs a `gpio_irq_chip`, and registers the gpiochip.
- Risks/study notes: edge-both is handled via `IRQ_TYPE_EDGE_BOTH` tests in ack/mask/unmask rather than explicit hardware both-edge programming; handler derives pending level interrupts by XORing DIN with programmed polarity; shared IRQ handling means spurious invocations are expected.
