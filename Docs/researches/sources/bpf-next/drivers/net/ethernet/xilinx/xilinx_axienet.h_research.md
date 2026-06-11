# Research: sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet.h

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet.h`
Purpose: shared register/constants/type header for the Xilinx AXI Ethernet driver family.

Important symbols/configuration:
- Defines frame-size constants, MAC option bits, AXI DMA register/descriptor layout, Ethernet MAC register map, MDIO control bits, PCS/PHY mode constants, feature flags, and statistics counter indexes.
- `struct axidma_bd` is the DMA descriptor ABI, including 64-bit address extensions and a trailing `struct sk_buff *skb` software field.
- `struct axienet_local` is the main driver-private state: phylink/PCS, clocks, MDIO bus, registers, RX/TX NAPI and DMA rings, DIM state, statistics synchronization, DMA-error work, and optional dmaengine integration.
- Inline helpers `axienet_ior/iow`, DMA register writes, and MDIO lock wrappers define the low-level access contract.

Dependencies:
- DIM library, phylink, clocks, netdev, DMA, VLAN, IRQ APIs.

Integration role:
- Establishes the contract used by the unseen AXI Ethernet source files, especially around phylink, DMA descriptor handling, stats maintenance, and MDIO teardown/setup.

Risks:
- This header mixes hardware ABI, feature detection, and a very large mutable driver state struct; edits require strong awareness of all call sites.
- Statistics state (`hw_stat_base`, `hw_last_counter`, `hw_stats_seqcount`, `reset_in_progress`) suggests concurrency-sensitive rollover handling; consumers must follow the locking model exactly.
- The descriptor format supports both legacy and newer 64-bit-capable DMA IP; address programming helpers depend on `XAE_FEATURE_DMA_64BIT` being accurate.

Study notes:
- For this subset, the key takeaway is architectural: AXI Ethernet is phylink-based, DMA-descriptor-driven, and more feature-rich than LL TEMAC, with built-in support for stats accounting, DIM, PCS handling, and optional dmaengine use.
