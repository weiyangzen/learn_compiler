# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe.h

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe.h`
- Purpose: defines the PPE/FOE ABI: bitfields, entry layouts, software flow tracking structs, accounting structs, and exported PPE APIs.
- Important symbols/config: FOE IB1/IB2 field macros for v1/v2 hardware; packet-type and state enums; layout structs `mtk_foe_{bridge,ipv4,ipv6,ipv6_6rd,...}`; size constants `MTK_FOE_ENTRY_V{1,2,3}_SIZE`; runtime structs `mtk_flow_entry` and `mtk_ppe`.
- Dependencies: Linux bitfield/rhashtable APIs and `ETH_ALEN`/network types via transitive kernel headers; callers rely on layout matching hardware exactly.
- Integration role: shared schema between PPE core, debugfs formatting, TC offload builder code, and `mtk_eth_soc.h` inline helpers.
- Risks/study notes: union layout and exact sizes are hardware-facing and must stay synchronized with SoC versions; the software-only bridge key uses `key_end`/`offsetof` tricks for rhashtable key sizing; `mtk_ppe_check_skb()` rate-limits subflow probing via `jiffies` and per-hash timestamps.
