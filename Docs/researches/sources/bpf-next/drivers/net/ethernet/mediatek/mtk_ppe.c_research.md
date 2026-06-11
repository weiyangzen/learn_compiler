# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe.c

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe.c`
- Purpose: implements PPE/FOE table management, including flow entry preparation/commit/clear, hash calculation, idle/accounting reads, cache control, lifecycle start/stop, and L2-subflow handling.
- Important symbols/config: global `ppe_lock`; `mtk_ppe_wait_busy`, `mtk_mib_entry_read`, `mtk_ppe_hash_entry`, `mtk_foe_entry_prepare`, `mtk_foe_entry_set_*`, `mtk_foe_entry_commit`, `__mtk_ppe_check_skb`, `mtk_ppe_start`, `mtk_ppe_stop`; `mtk_flow_l2_ht_params` backs bridge/L2 flow lookup.
- Dependencies: uses `mtk_eth_soc.h`, `mtk_ppe.h`, `mtk_ppe_regs.h`, Linux rhashtable, coherent DMA allocation, DSA metadata, IPv6 helpers, and register accessors from the core Ethernet driver.
- Integration role: this is the PPE backend consumed by TC flower offload, WED/PPE skb-assisted subflow creation, debugfs accounting, and the main Ethernet driver’s reset/startup paths.
- Risks/study notes: `mtk_ppe_deinit()` returns on the first null `eth->ppe[i]`, so later populated PPE instances would be skipped; L2 bridge handling is split between software hash state and lazily created hardware subflows; cache flush and memory barriers are critical to correctness; the single global spinlock serializes all PPE instances.
