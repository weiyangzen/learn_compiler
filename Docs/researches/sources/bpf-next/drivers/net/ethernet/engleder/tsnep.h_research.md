# Research: sources/bpf-next/drivers/net/ethernet/engleder/tsnep.h

Source group: `group-002447-753649c4d895`
Grouped report: `Docs/researches/groups/group-002447-753649c4d895_research.md`

## `sources/bpf-next/drivers/net/ethernet/engleder/tsnep.h`
- Purpose: central internal header for the TSNEP driver, defining adapter/queue/ring state and cross-file APIs.
- Important symbols/configuration: queue sizing macros (`TSNEP_RING_SIZE`, refill/reuse thresholds, page-count math); gate control state `struct tsnep_gcl`; RX flow classification types/rules; TX/RX descriptor bookkeeping structs `tsnep_tx_entry`, `tsnep_rx_entry`; runtime objects `tsnep_tx`, `tsnep_rx`, `tsnep_queue`, `tsnep_adapter`. Declares subsystems for PTP, TC, RXNFC, XDP, IRQ coalescing, and AF_XDP/XSK.
- Dependencies: includes `tsnep_hw.h` for hardware ABI and Linux platform/DMA/netdev/PHY/PTP/XDP headers. Optional self-test API is compile-time switched with `CONFIG_TSNEP_SELFTESTS`, with inline `-EOPNOTSUPP`/no-op fallbacks.
- Integration role: this is the shared in-memory model across the TSNEP translation units. It ties platform resources, PHY/PTP state, RXNFC/XDP configuration, and queue/NAPI state into one adapter object.
- Risks: many counters are plain `u32`/`int`, so ethtool-visible stats may wrap on long-running systems unless another layer compensates. Queue arrays are fixed at `TSNEP_MAX_QUEUES`, so hardware scaling beyond that would require ABI changes. Because this header exposes struct layout across object files, field changes are high-impact.
- Study notes: use this header as the map before reading implementation files. The most important relationships are `adapter -> queue -> {tx,rx}` and the per-descriptor entry structs that track DMA ownership and skb/xdp lifetimes.
