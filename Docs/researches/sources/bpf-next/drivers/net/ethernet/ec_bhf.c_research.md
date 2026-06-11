# Research: sources/bpf-next/drivers/net/ethernet/ec_bhf.c

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/ec_bhf.c`
- Purpose: PCI network driver for Beckhoff CX50xx EtherCAT master hardware on CCAT FPGA, using DMA-backed descriptor FIFOs and high-resolution timer polling rather than IRQ-driven RX/TX.
- Important symbols/config:
  - Polling interval: `TIMER_INTERVAL_NSEC`, module param `polling_frequency`.
  - Block-discovery offsets: `INFO_BLOCK_*`, `EC_*_OFFSET`, `DMA_CHAN_*`.
  - Descriptor layouts: `struct rx_header`, `struct rx_desc`, `struct tx_header`, `struct tx_desc`.
  - Per-device state: `struct ec_bhf_priv`, `struct bhf_dma`.
  - Core paths: `ec_bhf_probe()`, `ec_bhf_open()`, `ec_bhf_stop()`, `ec_bhf_start_xmit()`, `ec_bhf_process_rx()`, `ec_bhf_process_tx()`.
- Dependencies: Linux PCI, coherent DMA allocation, netdev/skbuff APIs, hrtimer, MMIO I/O. No visible phylib/ethtool support.
- Integration role: discovers the EtherCAT function through CCAT info blocks, maps BAR0/BAR2, allocates aligned DMA windows per DMA channel, feeds RX descriptors into hardware FIFOs, and polls completion state with an hrtimer.
- Risks:
  - No interrupt path; performance and latency are bound to the polling timer, and CPU cost depends on `polling_frequency`.
  - TX completion handling only wakes the queue when the next descriptor’s `sent` bit flips; queue/backpressure logic is minimal.
  - RX allocates a fresh skb and copies payload on every packet; no zero-copy or NAPI batching.
  - `ec_bhf_start_xmit()` assumes payload fits `PKT_PAYLOAD_SIZE`; visible code does not enforce MTU bounds explicitly here.
- Study notes: the critical logic is the DMA window alignment in `ec_bhf_alloc_dma_mem()` and the ring-like descriptor cycling implemented entirely in shared DMA memory plus FIFO MMIO doorbells.
