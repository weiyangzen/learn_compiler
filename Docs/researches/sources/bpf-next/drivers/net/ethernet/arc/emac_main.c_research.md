# Research: sources/bpf-next/drivers/net/ethernet/arc/emac_main.c

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/arc/emac_main.c`
Purpose/symbols: ARC EMAC network-driver core implementing probe/remove, PHY adjustment, NAPI RX/TX paths, interrupt handling, multicast/promisc filtering, stall recovery, MAC address programming, and netdev ops.
Dependencies/integration: Built on `emac.h`, OF/PHY/NAPI/DMA/netdev kernel APIs, and exported for reuse by platform glue; probe wires up MMIO, IRQ, DMA rings, MDIO, PHY, and the network device.
Risks/study notes: `arc_emac_open()` can fail mid-RX-ring setup without cleaning already allocated/mapped buffers; `arc_emac_stats()` adds hardware counters on each call without visible clearing, so counter semantics matter; and the descriptor path again assumes 32-bit DMA writes when storing buffer addresses.
