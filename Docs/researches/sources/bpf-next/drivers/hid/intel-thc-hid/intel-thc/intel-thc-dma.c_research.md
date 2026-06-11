# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-dma.c`
Purpose: DMA engine implementation for Intel THC. It allocates PRD tables and SG lists, configures RX/TX/SW DMA engines, reads received frames back from PRD-backed buffers, and performs TXDMA/SWDMA transactions.

Important symbols/configuration: initialization via `thc_dma_init()`, sizing via `thc_dma_set_max_packet_sizes()`, memory lifecycle (`thc_dma_allocate()`, `thc_dma_release()`), hardware programming (`thc_dma_configure()`, `thc_dma_unconfigure()`), receive path (`thc_rxdma_read()`), software-triggered DMA read (`thc_swdma_read()`), and transmit path (`thc_dma_write()`).

Dependencies: uses SG/DMA mapping APIs, wait queues and mutexes from `struct thc_device`, register programming from [`intel-thc-hw.h`](#), and data structure definitions from [`intel-thc-dma.h`](#). Calls back into device-layer helpers like `thc_interrupt_quiesce()` and I2C Rx feature toggles.

Integration role: this is the performance data path behind THC bulk input/output. RXDMA2 is explicitly started during configure and appears to be the main HID-data channel; SWDMA temporarily pauses RXDMAs and reuses hardware for transactional read sequences.

Risks: `setup_dma_buffers()` allocates incrementally but does not locally unwind partially allocated channel state on a mid-loop failure; cleanup relies on higher-level release logic. `thc_dma_write()` restores interrupt quiesce state only on the error path if it quiesced for `perf_limit`; on success it leaves quiesce management to prior hardware state assumptions. Pointer-wrap logic (`THC_POINTER_WRAPAROUND`, odd/even wrap values) is hardware-specific and easy to misuse if channel depth changes.

Study notes: PRD tables mirror SG lists, then are rewritten after each consumed RX buffer to “refill” descriptors. SWDMA is the most sequencing-sensitive path: it quiesces device interrupts, pauses RXDMA, disables I2C Rx size/delay features temporarily, performs SWDMA, restores feature bits, restarts RXDMA2, and unquiesces.
