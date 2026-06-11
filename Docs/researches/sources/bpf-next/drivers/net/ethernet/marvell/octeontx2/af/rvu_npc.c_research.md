# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.c

Source group: `group-002539-7a5de4e13f98`
Grouped report: `Docs/researches/groups/group-002539-7a5de4e13f98_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.c`
- Purpose: core AF-side NPC control for OcteonTX2/CN20K. It initializes parser/KPU/MKEX state, manages MCAM entries and counters, installs default unicast/promisc/broadcast/all-multicast rules, and implements most NPC mailbox handlers.
- Important symbols/config: reserved-entry layout (`RSVD_MCAM_ENTRIES_PER_PF`, `RSVD_MCAM_ENTRIES_PER_NIXLF`), interface helpers (`is_npc_intf_{rx,tx}`), MCAM bank mapping (`npc_get_bank`), keyword pack/unpack (`npc_get_keyword`, `npc_fill_entryword`), KPU/MKEX loaders (`npc_load_kpu_profile`, `npc_load_mkex_profile`), resource init/free (`npc_mcam_rsrcs_init`, `npc_mcam_rsrcs_deinit`), mailbox handlers for alloc/free/read/write/shift/counter ops.
- Dependencies: heavy use of `rvu_read64`/`rvu_write64`, NIX helpers (`nix_get_nixlf`, MCE APIs), CGX pkind programming, firmware loading/mapping, CN20K-specific helpers (`npc_cn20k_*`), and rule-building code in `rvu_npc_fs.c`.
- Integration role: this is the ownership and lifetime layer for NPC hardware state. `rvu_npc_fs.c` prepares match/action content, but this file owns where entries live, how they are enabled, and how per-PF/VF defaults are kept coherent.
- Risks: large CN20K vs legacy split means every path has dual semantics; `rvu_npc_update_flowkey_alg_idx()` updates VF flow actions twice for default-entry changes; `rvu_npc_install_allmulti_entry()` uses `is_lbk_vf(...) && is_sdp_vf(...)`, which looks logically suspect because it only rejects a function that is both; MCAM/counter teardown is lock-sensitive and spread across many helpers.
- Study notes: understand the reserved default-entry indexing first, then MCAM keyword packing, then parser-profile loading. Those three pieces explain most later flow behavior.
