# Research: sources/bpf-next/drivers/net/ethernet/calxeda/xgmac.c

Source group: `group-002423-1d8a899681d0`
Grouped report: `Docs/researches/groups/group-002423-1d8a899681d0_research.md`

## `sources/bpf-next/drivers/net/ethernet/calxeda/xgmac.c`
- Purpose: platform `net_device` driver for Calxeda 10G XGMAC MAC/DMA, implementing probe/open/stop, RX/TX rings, NAPI polling, ethtool, WoL, suspend/resume, and MAC/filter programming.
- Important symbols: dense MMIO register map (`XGMAC_*`, `DMA_*`), descriptor format `struct xgmac_dma_desc`, private state `struct xgmac_priv`, ring helpers (`dma_ring_incr/space/cnt`), descriptor helpers (`desc_*`), and feature limits like `DMA_RX_RING_SZ`, `DMA_TX_RING_SZ`, `XGMAC_MAX_MTU`.
- Dependencies: Linux net core (`net_device_ops`, NAPI, skb APIs), DMA mapping/coherent allocation, platform bus, ethtool, PM/WoL, interrupt APIs, CRC32 for multicast hash, and MMIO accessors.
- Integration role: binds via DT compatible `"calxeda,hb-xgmac"`, allocates coherent descriptor rings, programs MAC/DMA registers, exposes checksum offload/SG/highdma if hardware advertises them, and maps hardware MMC counters into `rtnl_link_stats64`/ethtool stats.
- Risks: RX path assumes every frame fits a single descriptor and drops multi-buffer packets; several reset/flush paths spin in polling loops; queue wake/stop depends on memory barriers and ring accounting correctness; PM/WoL uses a separate PMT IRQ and partially different suspend path; multicast/unicast filter programming is split between perfect filtering and CRC-hash fallback.
- Study notes: trace `xgmac_probe -> xgmac_open -> xgmac_hw_init/xgmac_dma_desc_rings_init`, then the fast paths `xgmac_xmit`, `xgmac_tx_complete`, `xgmac_rx`, `xgmac_interrupt/xgmac_poll`; descriptor ownership transitions are central to understanding correctness.
