# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_regs.h

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_regs.h`
- Purpose: register map and bit definitions for PPE core, flow config, table config, cache/MIB control, and related hardware knobs.
- Important symbols/config: `MTK_PPE_GLO_CFG`, `MTK_PPE_FLOW_CFG`, `MTK_PPE_TB_CFG`, age/bind/keepalive registers, VLAN MTU registers, cache/MIB registers, and scan/keepalive/search-miss enums.
- Dependencies: bit macros from kernel headers; consumed by `mtk_ppe.c` and any low-level PPE diagnostics.
- Integration role: raw register vocabulary for PPE bring-up, stop/reset, MIB access, and runtime policy configuration.
- Risks/study notes: there is an apparent typo in `MTK_PPE_GLO_CFG_MCAST_ENTRIES` using `GNEMASK` instead of `GENMASK`; `MTK_PPE_KEEPALIVE` is defined twice; these are the kinds of low-level header defects that can silently block reuse or future edits.
