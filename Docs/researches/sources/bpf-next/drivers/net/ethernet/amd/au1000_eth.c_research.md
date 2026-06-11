# Research: sources/bpf-next/drivers/net/ethernet/amd/au1000_eth.c

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/au1000_eth.c`
Purpose/integration: Platform driver for Alchemy Au1x00 on-chip Ethernet using register-backed “rings” (four TX/four RX MMIO descriptors), coherent buffer pools, PHY framework/MDIO support, ethtool, and simple interrupt handling. Core symbols are `au1000_enable_mac()`, `au1000_mii_probe()`, `au1000_init()`, `au1000_rx()`, `au1000_tx()`, and `au1000_probe()`.
Risks/study notes: `au1000_rx()` has a visible drop-path bug: on SKB allocation failure it `continue`s without rearming the descriptor or advancing `rx_head`; `au1000_ReleaseDB()` also appears to build the free list incorrectly by linking the old head to the new node instead of the reverse. The PHY fallback search in `au1000_mii_probe()` is also suspicious, making this file notable for both PHY-framework integration and subtle ring/resource-management hazards.
