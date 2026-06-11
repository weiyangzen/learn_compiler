# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_debugfs.c

Source group: `group-002547-a7ba5f5137ef`
Grouped report: `Docs/researches/groups/group-002547-a7ba5f5137ef_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_ppe_debugfs.c`
- Purpose: exposes PPE flow table state through debugfs for all entries or only bound entries.
- Important symbols/config: formatting helpers `mtk_foe_entry_state_str`, `mtk_foe_pkt_type_str`, `mtk_print_addr_info`; main walkers `mtk_ppe_debugfs_foe_show`, `mtk_ppe_debugfs_foe_all_show`, `mtk_ppe_debugfs_foe_bind_show`; `mtk_ppe_debugfs_init()` creates `ppeN/entries` and `ppeN/bind`.
- Dependencies: uses `seq_file`, `debugfs`, IPv6 formatting helpers, and the PPE/core header types.
- Integration role: diagnostic surface for PPE offload state, including tuple data, MAC/VLAN metadata, raw `ib1/ib2`, and accounting counters via `mtk_foe_entry_get_mib()`.
- Risks/study notes: output is best-effort and somewhat layout-dependent; for IPv4 route entries the printed `new=` tuple may be uninteresting or zero-filled; debugfs has no locking beyond whatever the PPE helpers provide, so snapshots can race live updates.
