# Research: sources/bpf-next/drivers/extcon/extcon-max3355.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-max3355.c`
- Purpose: very small GPIO-backed driver for MAX3355 USB OTG role detection.
- Important symbols: `struct max3355_data`, cable list `{ EXTCON_USB, EXTCON_USB_HOST }`, and `max3355_id_irq()` which infers role from the ID pin.
- Integration/deps: two GPIOs (`id`, `maxim,shdn`), one IRQ derived from the ID GPIO, extcon managed lifecycle, and DT compatible `maxim,max3355`.
- Risks/study notes: the hardware only signals host-cable presence, so the driver synthesizes the opposite peripheral state on detach/attach transitions. That is pragmatic but means `EXTCON_USB` here is inferred, not directly sensed.
