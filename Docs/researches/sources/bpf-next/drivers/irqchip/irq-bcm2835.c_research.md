# Research: sources/bpf-next/drivers/irqchip/irq-bcm2835.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-bcm2835.c`
- Purpose: root or cascaded IRQ controller for BCM2835/2836 ARMCTRL, with special handling for banked pending registers and “shortcut” bank-0 summary bits.
- Important symbols: `MAKE_HWIRQ`, bank/shortcut masks, `shortcuts[]`, and singleton `intc`.
- Core flow: `get_next_armctrl_hwirq()` decodes pending state in bank 0 first, honoring shortcut quirks before falling back to bank 1/2 summary bits. Root and chained handlers loop until no more hwirqs remain.
- Domain/config: `armctrl_xlate()` expects `<bank irq>` DT cells; `armctrl_of_init()` maps registers, creates one linear domain large enough for encoded `(bank,bit)` hwirqs, installs `armctrl_chip`, and disables any bootloader-left enabled IRQs/FIQ.
- Integration role: on BCM2835 it becomes the architecture root handler via `set_handle_irq`; on BCM2836 it is itself chained under a parent interrupt.
- Risks/study notes: comments document three hardware quirks that drive the unusual dispatch order; no explicit ack path because child devices are expected to clear sources; shortcut lines cannot be masked through bank 0 even though they appear there.
