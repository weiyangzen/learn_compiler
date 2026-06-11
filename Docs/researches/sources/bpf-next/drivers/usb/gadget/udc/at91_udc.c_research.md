# Research: sources/bpf-next/drivers/usb/gadget/udc/at91_udc.c

Source group: `group-003422-4f506cbf6f7c`
Grouped report: `Docs/researches/groups/group-003422-4f506cbf6f7c_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/at91_udc.c`
- Purpose: full-speed, PIO-only UDC driver for several AT91 USB peripheral controllers, with GPIO-managed VBUS/pullup, endpoint FIFO handling, control-transfer state handling, and optional `/proc` debug output.
- Important symbols: request completion path `done()`/`nuke()`, FIFO primitives `read_fifo()` and `write_fifo()`, endpoint ops `at91_ep_*`, EP0 setup engine `handle_setup()`/`handle_ep0()`, IRQ handler `at91_udc_irq()`, and board-variant init/pullup hooks.
- Configuration: endpoint capabilities and names come from `ep_info[]`; SoC-specific init functions set per-endpoint maxpacket sizes and pullup strategy; DT parsing wires `atmel,vbus`, `atmel,pullup`, and `atmel,vbus-polled`.
- Dependencies: relies on `at91_udc.h` register definitions/state structs, raw MMIO accessors, clocks, GPIO descriptors, optional syscon/regmap for matrix pullup control, and gadget driver callbacks.
- Integration role: bridges legacy AT91 UDP hardware to the Linux gadget API, with clock gating and VBUS session management tightly coupled to suspend/resume and pullup visibility.
- Risks: control-OUT “deferred response” mode is explicitly unsupported and will stall; endpoint CSR bits have hazardous read/modify/write semantics, so helper comments are important for safe changes; many paths assume single-lock serialization and clocked hardware state.
