# Research: sources/bpf-next/drivers/net/ethernet/lantiq_etop.c

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/lantiq_etop.c`
- Purpose: Lantiq ETOP SoC Ethernet MAC driver using the shared `xway_dma` engine and Linux phylib/MDIO.
- Important symbols/configuration:
  - Global MMIO base `ltq_etop_membase`; register helpers `ltq_etop_r32/w32`.
  - Static DMA channel assignment: TX channel `1`, RX channel `6`.
  - Core lifecycle: `ltq_etop_probe()`, `ltq_etop_init()` via `.ndo_init`, `ltq_etop_open()`, `ltq_etop_stop()`, `ltq_etop_remove()`.
  - DMA/NAPI: `ltq_etop_hw_init()`, `ltq_etop_poll_rx()`, `ltq_etop_poll_tx()`, `ltq_etop_dma_irq()`.
  - MDIO/phylib: `ltq_etop_mdio_init()`, `ltq_etop_mdio_rd()`, `ltq_etop_mdio_wr()`, `ltq_etop_mdio_probe()`.
- Dependencies:
  - Lantiq SoC helpers (`ltq_r32`, PMU, platform data), `xway_dma`, phylib, platform properties `lantiq,tx-burst-length` and `lantiq,rx-burst-length`.
- Integration role:
  - Bridges platform data (`struct ltq_eth_data`) and device properties into PPE/ETOP register programming plus DMA setup.
  - Uses separate NAPI instances per active RX/TX DMA channel.
- Risks:
  - `ltq_etop_alloc_skb()` maps DMA then overwrites descriptor address with `CPHYSADDR(ch->skb[..]->data)`, which is visibly inconsistent with the mapping result.
  - `.ndo_init` performs hardware bring-up and can unregister/free the netdev on failure, which is unusual and worth tracing carefully.
  - No visible checksum/TSO offload logic; receive path is minimal and uses `netif_receive_skb()`.
  - Global `ltq_etop_membase` implies only one active mapping assumption.
- Study notes:
  - Read together with `xway_dma` definitions; descriptor control fields are external.
  - PHY link callback is intentionally empty; phylib handles state while MAC config is mostly static.
