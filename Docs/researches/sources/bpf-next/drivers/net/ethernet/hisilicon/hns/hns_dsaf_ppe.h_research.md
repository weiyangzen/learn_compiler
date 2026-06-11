# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_ppe.h

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns/hns_dsaf_ppe.h`
Declares PPE constants, mode enums, stats/control-block layouts, and the exported PPE API used by the rest of the HNS stack. Important definitions are RSS sizes (`HNS_PPEV2_RSS_*`), dump/stat counts (`ETH_PPE_DUMP_NUM`, `ETH_PPE_STATIC_NUM`), `enum ppe_qid_mode`, and the flexible-array-backed `struct ppe_common_cb` / per-port `struct hns_ppe_cb`. Dependencies are `hns_dsaf_main.h`, `hns_dsaf_mac.h`, and `hns_dsaf_rcb.h`, so this header is part of the shared ABI between PPE, MAC, and ring-buffer management. Integration-wise it is the contract that lets the NIC/AE layer enable TSO/RSS, fetch stats, and reset PPE common blocks. Risk/study note: queue-mode meanings are encoded only in comments and hardware knowledge, so this header is a useful map for understanding later mode-selection switches.
