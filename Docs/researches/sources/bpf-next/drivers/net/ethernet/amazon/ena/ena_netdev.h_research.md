# Research: sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_netdev.h

Source group: `group-002385-5752d34e8874`
Grouped report: `Docs/researches/groups/group-002385-5752d34e8874_research.md`

## `sources/bpf-next/drivers/net/ethernet/amazon/ena/ena_netdev.h`
- Purpose: central ENA driver declarations, constants, data structures, and lightweight helpers shared across the ENA source set.
- Important symbols: adapter/ring/NAPI/IRQ structs (`ena_adapter`, `ena_ring`, `ena_napi`, `ena_irq`), stat structs, queue-index macros (`ENA_IO_TXQ_IDX`, `ENA_IO_RXQ_IDX`), ring sizing constants, and helpers `ena_reset_device()`, `ena_increase_stat()`, `ena_ring_tx_doorbell()`.
- Dependencies: includes major kernel net/XDP/devlink headers plus `ena_com.h` and `ena_eth_com.h`; many other source files include this as the primary interface.
- Integration role: defines the in-memory state model for the ENA driver, including how XDP queues are represented alongside normal queues, how statistics are synchronized, and which exported functions tie files together.
- Risks: large fixed-size arrays use `ENA_MAX_NUM_IO_QUEUES`; ring indices/macros assume power-of-two sizes; `ena_tx_buffer` overlays `skb` and `xdpf`, so callers must obey queue type and completion discipline.
- Study notes: understanding `ena_ring` and `ena_adapter` is prerequisite for reading any ENA `.c` file. The queue index conversion macros are also critical for RSS/XDP interpretation.
