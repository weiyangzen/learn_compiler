# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_debugfs.c

Source group: `group-002629-253c4859593a`
Grouped report: `Docs/researches/groups/group-002629-253c4859593a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/ppe/ppe_debugfs.c`
Purpose: debugfs-based PPE counter inspection and clearing. Important symbols are the counter-size/type enums, `struct ppe_debugfs_entry`, the per-domain readers (`ppe_bm_counter_get`, `ppe_parse_pkt_counter_get`, etc.), generic helpers `ppe_pkt_cnt_get()`/`ppe_tbl_pkt_cnt_clear()`, and `ppe_debugfs_setup()/teardown()`. Dependencies are debugfs, seq_file, regmap, and the large counter/register catalog in `ppe_regs.h`. Risks/study notes: files are created read-only (`0444`) but wired to `DEFINE_SHOW_STORE_ATTRIBUTE`, so the write-clear path may be unreachable from userspace with current permissions.
