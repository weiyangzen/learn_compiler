# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_main.c

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe_main.c`
- Purpose: core PCI/netdev implementation for the PCH/OKI Gigabit Ethernet device, including probe/remove, open/stop, DMA ring management, interrupt/NAPI handling, multicast programming, watchdog link maintenance, WoL, PCI error recovery, suspend/resume, and PTP timestamp hooks.
- Important symbols/configuration: `PCH_GBE_MAR_ENTRIES=16`, `DSC_INIT16=0xC000`, watchdog period `5*HZ`, BAR index `1`, RX buffer thresholds, feature flags, and several helper macros (`PCH_GBE_DESC_UNUSED`, descriptor accessors). `pch_gbe_netdev_ops` wires ndo callbacks; `pch_gbe_pcidev_id[]` includes MinnowBoard-specific platform data.
- Data path/integration: `pch_gbe_probe()` enables PCI, maps BAR, initializes adapter state, resets MAC, initializes PHY and options, then registers the netdev. `pch_gbe_open()` allocates descriptor rings and powers up PHY; `pch_gbe_up()` programs MAC/DMA, allocates RX pool and TX skbs, enables RX DMA/MAC, NAPI, IRQ, and queue. TX path copies skb data into preallocated per-descriptor skb buffers with 2-byte padding, then maps DMA and advances `TX_DSC_SW_P`. RX path in `pch_gbe_clean_rx()` unmaps RX buffers, copies from coherent pool into skb, timestamps if enabled, and feeds GRO.
- Dependencies: PCI core, NAPI, MII helpers, PTP classification and `ptp_pch` support, GPIO lookup/reset handling for MinnowBoard AR803X PHYs, plus helper modules declared in `pch_gbe.h`.
- Risks: heavy copy-based buffering on both TX and RX; no scatter-gather. Interrupt handler has nested `if` formatting around `PCH_GBE_INT_RX_FIFO_ERR` that is legal but easy to misread. Link maintenance uses legacy `mii_ethtool_gset`/`ethtool_cmd`. RX pool allocation reserves an extra 2 MB (`PCH_GBE_RESERVE_MEMORY`) regardless of count, which is notable memory overhead. PTP TX timestamping polls in a busy loop.
- Study notes: follow `pch_gbe_up()/down()` for lifecycle, `pch_gbe_clean_rx()/clean_tx()` for descriptor semantics, and the MinnowBoard `platform_init` path for board-specific PHY reset behavior.
