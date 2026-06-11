# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_rcb.c

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_rcb.c`
Implements the RCB (ring control/buffer) hardware side: ring/common allocation, MMIO programming of descriptor rings, interrupt mask/clear helpers, reset/wait routines, coalescing controls, and ethtool stats/register dumps. Important symbols include `hns_rcb_common_init_hw()` for common-block setup, `hns_rcb_get_cfg()` for ring IRQ/base-address discovery, `hns_rcb_ring_init()` / `hns_rcb_init_hw()` for RX/TX ring programming, and the coalescing helpers `hns_rcb_set_*coalesced*()` / `hns_rcb_set_coalesce_usecs()`. It depends on DSAF/PPE shared state (`dsaf_device`, `ppe_common_cb`), platform IRQ enumeration, and many register constants from `hns_dsaf_reg.h`; `hns_rcb_update_stats()` explicitly joins RCB packet counts with PPE queue counters. Main risks/study points: ring count and IRQ layout vary heavily by `dsaf_mode` and hardware version, some writes appear to overload “BD num / pktline” registers with `port_id_in_comm`, timeout/reset loops are heuristic, and several APIs accept invalid hardware states by logging and continuing.
