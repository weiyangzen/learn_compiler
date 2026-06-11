# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800mmio.c

Source group: `group-002851-ef5272f6c5c8`
Grouped report: `Docs/researches/groups/group-002851-ef5272f6c5c8_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2800mmio.c`
- Purpose: MMIO transport implementation for RT2800 queue, descriptor, interrupt, and radio bring-up paths shared by PCI and SoC frontends.
- Important symbols: `rt2800mmio_get_dma_done`, `rt2800mmio_write_tx_desc`, `rt2800mmio_fill_rxdone`, `rt2800mmio_interrupt`, `rt2800mmio_toggle_irq`, queue start/stop/kick/flush/init helpers, and MMIO-specific TX status timeout/work handling.
- Dependencies: uses MMIO register accessors from `rt2x00mmio.h`, descriptor bitfields from `rt2800mmio.h`, shared RT2800 logic (`rt2800_txdone`, `rt2800_process_rxwi`, `rt2800_enable_radio`), and generic queue/tasklet/workqueue primitives from `rt2x00`.
- Integration role: implements the bus-neutral services referenced by `rt2800_ops` and `rt2x00lib_ops` in `rt2800pci.c` and `rt2800soc.c`; central bridge between generic queue logic and hardware rings/registers.
- Risks: interrupt masking/unmasking is lock-sensitive; TX status handling splits work between ISR, FIFO, tasklet, timer, and workqueue, so ordering bugs can lose completions. `rt2800mmio_tbtt_tasklet` contains a hardware-timer skew workaround that is easy to break if beacon timing is refactored.
- Study notes: descriptor programming shows the MMIO TX data layout assumption: buffer 0 holds TXWI only, buffer 1 holds 802.11 header/payload. Queue init and `init_queues` are the best entry points for ring layout.
