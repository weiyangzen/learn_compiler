# Research: sources/bpf-next/drivers/net/ethernet/cirrus/ep93xx_eth.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cirrus/ep93xx_eth.c`
- Purpose: platform driver for the EP93xx on-chip Ethernet MAC using descriptor rings, DMA-mapped packet buffers, NAPI RX polling, MII/MDIO management, and ethtool/netdev integration.
- Important symbols/config: fixed queue sizes `RX_QUEUE_ENTRIES=64`, `TX_QUEUE_ENTRIES=8`, register block definitions `REG_*`, descriptor/status layouts (`ep93xx_rdesc`, `ep93xx_tdesc`, `ep93xx_rstat`, `ep93xx_tstat`), and `struct ep93xx_priv` holding MMIO base, coherent descriptor memory, buffer arrays, locks, NAPI, and `mii_if_info`.
- Data/control flow: `ep93xx_start_hw()` resets MAC, programs descriptor/status ring base addresses, enables RX/TX DMA engines, writes MAC/max-frame/filter registers, and turns on interrupts; `ep93xx_irq()` schedules NAPI for RX and services TX completion; `ep93xx_poll()` drains RX via `ep93xx_rx()` and reenables interrupts when budget is not exhausted.
- Dependencies/integration: relies on platform resources, DT `phy-handle` with PHY `reg`, generic MII helpers (`generic_mii_ioctl`, `mii_ethtool_*`, `mii_link_ok`), coherent DMA APIs, and standard `net_device_ops`/`ethtool_ops`; probe reads factory MAC from MMIO offset `0x50`.
- Buffer model: descriptors are coherent, packet payload buffers are individually `kmalloc`+`dma_map_single`; RX copies from DMA buffers into fresh SKBs, TX copies SKB data into preallocated DMA buffers before enqueue.
- Risks/study notes: TX queue fullness is tracked by `tx_pending` with stop/wake semantics; RX path assumes one-buffer frames and logs critical errors for unexpected multi-buffer conditions; cleanup is sensitive because probe uses plain `ioremap`/`request_mem_region` rather than managed teardown for all resources.
