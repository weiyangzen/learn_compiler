# Research: sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/main.c

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apm/xgene-v2/main.c`
- Purpose: main netdev/platform driver for X-Gene v2, covering probe/remove, rings, IRQ/NAPI, TX/RX path, timeout recovery, and resource discovery.
- Important symbols/config: `xge_probe`, `xge_open`, `xge_close`, `xge_start_xmit`, `xge_rx_poll`, and descriptor-ring lifecycle helpers; enables `NETIF_F_GSO` and `NETIF_F_GRO`.
- Dependencies/integration: integrates platform resources, DMA, phylib/MDIO, CSR helpers, ring helpers, and ethtool; registers a single `platform_driver` for ACPI ID `APMC0D80`.
- Risks/study notes: TX only copies `skb_headlen(skb)` into a fresh coherent buffer and ignores frags/nonlinear payload, which is a poor match for advertised GSO; `xge_start_xmit` uses a `static dma_addr_t`, which is unnecessary shared state; the open error path after `napi_enable`/ring creation does not unwind resources on IRQ request failure.
