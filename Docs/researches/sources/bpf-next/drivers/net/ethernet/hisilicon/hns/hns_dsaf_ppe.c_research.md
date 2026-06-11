# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_ppe.c

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_ppe.c`
Implements the HNS packet-processing engine (PPE) control path: allocates per-common/per-port control blocks, resets hardware, programs queue-ID mode, RSS state, checksum/VLAN/TSO knobs, exposes ethtool stats/register dumps, and coordinates PPE bring-up with the paired RCB block. Key symbols are `hns_ppe_common_init_hw()` for DSAF-mode-to-`ppe_qid_mode` mapping, `hns_ppe_init_hw()` for per-port reset/default programming, `hns_ppe_set_rss_key()` / `hns_ppe_set_indir_table()` for v2 RSS programming, and `hns_ppe_reset_common()` / `hns_ppe_init()` for top-level sequencing. It depends on `dsaf_*` MMIO helpers and register definitions from the DSAF layer, plus `misc_op->ppe*_srst()` reset hooks and RCB helpers such as `hns_rcb_common_init_hw()`. Main risks/study points: many behaviors are version- and mode-dependent (`AE_IS_VER1`, debug/service mode, `dsaf_mode` switch), stats are accumulated from clear-on-read-ish hardware counters without explicit locking, register dump layouts are hard-coded by index, and reset paths quietly return on partial failures.
