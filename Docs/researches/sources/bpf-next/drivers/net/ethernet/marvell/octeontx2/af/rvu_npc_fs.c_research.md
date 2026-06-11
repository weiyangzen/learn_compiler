# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.c

Source group: `group-002539-7a5de4e13f98`
Grouped report: `Docs/researches/groups/group-002539-7a5de4e13f98_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.c`
- Purpose: flow-steering layer above raw MCAM programming. It discovers which packet fields are present in the active KEX profile, builds match keywords from `flow_msg`, tracks installed rules, and services flow install/delete/status mailbox requests.
- Important symbols/config: field-name table `npc_flow_names`, KEX scanners (`npc_scan_kex`, `npc_scan_ldata`, `npc_scan_parse_result`), overlap validation (`npc_check_overlap*`), feature synthesis (`npc_set_features`, `npc_handle_multi_layer_fields`), entry builders (`npc_update_entry`, `npc_update_flow`), rule-list helpers (`rvu_mcam_find_rule`, `rvu_mcam_add_rule`), and flow install path (`rvu_mbox_handler_npc_install_flow`).
- Dependencies: MCAM ownership APIs from `rvu_npc.c`, hash augmentation from `rvu_npc_hash.c`, CN20K entry formats, switchdev lock (`rswitch->switch_lock`), multicast group helpers, and mailbox structs from the wider AF code.
- Integration role: converts user/PF/VF flow requests into hardware-ready MCAM entries while enforcing what the currently programmed parser profile can actually match.
- Risks: behavior depends directly on live KEX register contents, so profile changes can silently change supported fields; `rvu_mbox_handler_npc_delete_flow()` checks `if (blkaddr)` before reading a counter, which skips valid block address `0`; `npc_update_dmac_value()` temporarily drops `mcam->lock` inside a caller-held iteration, making the lock discipline subtle.
- Study notes: the key idea is “scan hardware extraction layout first, then build matches against that discovered layout.” The overlap detection and multi-layer Ethertype/VLAN normalization are central.
