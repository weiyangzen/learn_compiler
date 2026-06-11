# Research: sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_common.h

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/samsung/sxgbe/sxgbe_common.h`
- Purpose: shared SXGBE driver contract header. It centralizes constants, statistics structures, hardware capability descriptions, queue/private-data layouts, and operation vtables.
- Important symbols: queue counts (`SXGBE_TX_QUEUES`, `SXGBE_RX_QUEUES`), RIWT/coalescing bounds, flow control flags, register-space dump bounds, `struct sxgbe_extra_stats`, `struct sxgbe_core_ops`, `struct sxgbe_dma_ops`, `struct sxgbe_mtl_ops`, queue structs, `struct sxgbe_hw_features`, and `struct sxgbe_priv_data`.
- Dependencies: Linux netdev/PHY/PTP/clock types plus other SXGBE headers for descriptor/DMA types.
- Integration role: acts as the internal ABI between main driver logic and backend blocks (`core`, `dma`, `desc`, `mtl`). `sxgbe_priv_data` is the central runtime object other source files consume.
- Risks: many packed bit/queue assumptions are encoded as macros rather than runtime-checked capabilities; `NETIF_F_HW_VLAN_ALL` broadens feature advertisement and must match actual hardware programming elsewhere.
- Study notes: start with `sxgbe_priv_data` and the ops tables; they define how the implementation is decomposed. The stats struct also maps directly into ethtool exposure.
