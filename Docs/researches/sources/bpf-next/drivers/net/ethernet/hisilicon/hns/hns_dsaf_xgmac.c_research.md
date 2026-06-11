# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_xgmac.c

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_xgmac.c`
Provides the XGMAC-specific MAC driver implementation for 10G ports: reset/init, enable/disable TX/RX, pause/FEC/max-frame configuration, link-info reporting, statistics collection, register dumping, and vtable construction via `hns_xgmac_config()`. Key symbols are the `g_xgmac_stats_string` table, `hns_xgmac_init()`, `hns_xgmac_update_stats()`, and the function-pointer population in `hns_xgmac_config()`. Dependencies include `struct mac_driver` / `hns_mac_cb` APIs from the MAC layer, DSAF register helpers, and `misc_op->xge_srst()` reset hooks from the device core. Risks/study points: stats are read as 64-bit MMIO counters but copied into software snapshots without clear accumulation semantics, loop-fault/rf handling is programmed implicitly during enable/disable, and many MAC operations are deliberately `NULL`, so callers must tolerate feature gaps.
