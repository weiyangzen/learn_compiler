# Research: sources/bpf-next/drivers/usb/gadget/udc/goku_udc.h

Source group: `group-003425-475682b3b8e9`
Grouped report: `Docs/researches/groups/group-003425-475682b3b8e9_research.md`

## `sources/bpf-next/drivers/usb/gadget/udc/goku_udc.h`
- Purpose: register map and private type definitions for the Toshiba PCI UDC, including interrupt bits, DMA control bits, endpoint state/command fields, driver structs, and logging helpers.
- Important symbols/configuration: `struct goku_udc_regs` models the entire BAR0 block; `INT_*`, `MST_*`, `EPxSTATUS_*`, `COMMAND_*`, and `G_REQMODE_*` define nearly all hardware interaction; `UDC_MSTWR_ENDPOINT` and `UDC_MSTRD_ENDPOINT` hard-code the DMA-capable endpoints.
- ABI/binary-tooling relevance: this packed MMIO struct is the hardware interface used by `readl()`/`writel()`. Endpoint FIFO/status/mode arrays and setup-packet registers show exactly how control and data phases are exposed.
- Integration role: `struct goku_ep`, `struct goku_request`, and `struct goku_udc` hold queue state, DMA/PIO mode selection, ep0 state, IRQ accounting, and PCI resource ownership for `goku_udc.c`.
- Risks/study notes: the header assumes fixed endpoint topology and a specific `dma_master` connection mode; `MAX_EP0_SIZE` is only 8 even though the comment notes the fifo is larger; the logging macros are compile-time gated by `DEBUG`/`VERBOSE`, so most traces disappear in normal builds.
