# Research: sources/bpf-next/drivers/usb/renesas_usbhs/fifo.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/fifo.c`
- Purpose: packet engine for FIFO transfers, handling queueing, PIO paths, DMA paths, DCP control/data/status stages, and BRDY/BEMP interrupt-driven progress.
- Important symbols/config: `usbhs_pkt_*()` queue API, handler vtables in `struct usbhs_pkt_handle`, PIO handlers (`usbhs_fifo_pio_push/pop_handler`), DMA handlers (`usbhs_fifo_dma_push/pop_handler`), FIFO selection/barrier/clear helpers, and DMA init/complete plumbing.
- Dependencies/integration: tightly coupled to `pipe.c` for pipe state and `mod.c` for IRQ callback registration; host and gadget paths both enqueue `usbhs_pkt`s and rely on these handlers to complete URBs/requests.
- Risks/study notes: behavior is highly stateful and lock-heavy; DMA use is gated by transfer size, endpoint type, alignment, and available channels, with fallback to PIO; several paths depend on preserving DATA0/1 and FIFO selection ordering correctly to avoid stuck transfers.
