# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-nuss.c

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpsw-nuss.c`
- Purpose: main TI K3 AM65 CPSW NUSS Ethernet driver. It owns probe/remove, runtime PM, netdev lifecycle, DMA channel/descriptor setup, RX/TX fast paths, XDP, phylink MAC callbacks, VLAN/ALE programming, devlink switch-mode control, notifier registration, and suspend/resume.
- Important symbols/config:
  `struct am65_cpsw_common` is the hub object; `am65_cpsw_nuss_probe()` wires SoC data, I/O regions, ALE, CPTS, ports, DMA channels, netdevs, and notifiers. `am65_cpsw_nuss_common_open()/common_stop()` program global CPSW state. RX/TX queue creation is split into `am65_cpsw_create_rxqs()/txqs()` and lower-level DMA helpers.
  XDP entry points are `am65_cpsw_run_xdp()`, `am65_cpsw_xdp_tx_frame()`, `am65_cpsw_ndo_bpf()`, `am65_cpsw_ndo_xdp_xmit()`.
  Timestamping is controlled by `am65_cpsw_nuss_hwtstamp_set/get()` and integrated with CPTS through `am65_cpts_*`.
- Dependencies/integration:
  Strong coupling to TI UDMA/CPPI5 (`k3_udma_glue_*`, `k3_cppi_desc_pool_*`), ALE (`cpsw_ale_*`), MAC sliver (`cpsw_sl_*`), phylink, page_pool/XDP APIs, devlink, switchdev, and the QoS/CPTS submodules in sibling files.
  Device-tree parsing (`ethernet-ports`, `mdio`, `cpts`, PHYs, MAC addresses, optional serdes PHY) drives hardware topology.
- Risks:
  RX/TX teardown and cleanup paths are complex and highly stateful; errors around descriptor ownership, DMA unmap symmetry, or `usage_count`/PM balancing would be subtle.
  The driver mixes EMAC and switch modes, bridge offload, DSA compatibility tweaks, XDP, timestamping, and suspend/resume; mode transitions are a likely regression surface.
  Queue-stopping logic depends on descriptor availability thresholds and memory barriers.
- Study notes:
  Read this as layers: probe/init, port/netdev open/stop, DMA queue management, RX/TX datapath, phylink callbacks, then switch/devlink plumbing.
  Track `port_id` carefully: host port is `0`, external ports are indexed from `1`, while `common->ports[]` is zero-based via `am65_common_get_port(common, id)`.
