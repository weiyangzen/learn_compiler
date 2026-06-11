# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bcmsysport.c

Source group: `group-002400-02c1cf7e3ea3`
Grouped report: `Docs/researches/groups/group-002400-02c1cf7e3ea3_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bcmsysport.c`
- Full Broadcom BCM7xxx System Port MAC driver implementation: ethtool/WoL/coalescing, RX/TX DMA ring management, NAPI/IRQ handling, PHY integration, DSA queue mapping, probe/remove, and suspend/resume paths.
- Important symbols are the Lite-vs-full register helpers (`rdma_readl`, `tdma_control_bit`), feature setters (`bcm_sysport_set_rx_csum`, `bcm_sysport_set_tx_csum`), RX/TX fast paths (`bcm_sysport_desc_rx`, `bcm_sysport_xmit`, reclaim helpers), lifecycle (`bcm_sysport_open/stop/probe/resume`), and ethtool rule/WoL handlers. Hardware stats are driven by `bcm_sysport_gstrings_stats`, which must match the hardware/UAPI layout defined in the header.
- Depends on phylib, NAPI, DMA mapping, ethtool, devicetree PHY discovery, DSA/Broadcom tag helpers, DIM (`net_dim`), clocks, and the register/structure definitions in `bcmsysport.h` plus `unimac.h`. Integration role is a complete `platform_driver` exposing a `net_device` with per-TX-queue NAPI and optional DSA queue inspection.
- Risks/study notes: this code has many hardware-specific conditionals for `is_lite`; stats indexing in `bcm_sysport_get_stats()` mixes `i` and `j` and is worth careful audit; RX refill failure handling intentionally drops packets but leaves descriptor ownership assumptions implicit; suspend/resume/WoL paths reprogram filters and clocks in a fragile order.
