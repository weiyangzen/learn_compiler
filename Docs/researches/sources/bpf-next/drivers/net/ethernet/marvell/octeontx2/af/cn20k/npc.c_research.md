# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.c

Source group: `group-002533-0d77d91815c3`
Grouped report: `Docs/researches/groups/group-002533-0d77d91815c3_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/npc.c`
- Purpose: CN20K-specific AF-side NPC implementation. It programs parser/KPU/KPM state, MKEX extractor profiles, extended MCAM entries, CN20K mailbox handlers, MCAM subbank allocation, virtual-index mapping, default rule management, and defragmentation.
- Important symbols/config: `npc_priv` is the global state bucket for bank/subbank geometry and all xarray maps. `npc_mkex_extr_default` is the built-in MKEX profile. `KEX_EXTR_CFG`, `NPC_DFT_RULE_ID_*`, `NPC_DFT_RULE_PRIO`, and `KPU_OFFSET` encode key hardware conventions. Virtual MCAM indices start at `bank_depth * 2`; real-vs-virtual translation is via `xa_idx2vidx_map`/`xa_vidx2idx_map`.
- Dependencies: heavy use of `rvu_read64`/`rvu_write64`, CN20K register macros from `cn20k/reg.h`, shared mailbox/request structs from `mbox.h`, and parser/profile types from `npc.h` plus other NPC headers. Resource accounting depends on Linux `xarray`, bitmaps, mutexes, and the shared `rvu->hw->mcam` state.
- Integration role: this is the CN20K backend behind AF mailbox operations such as `NPC_CN20K_MCAM_*`, `NPC_MCAM_DEFRAG`, `NPC_MCAM_GET_NUM_KWS`, and default-rule discovery. It also bridges firmware/profile blobs into live hardware state through `npc_cn20k_apply_custom_kpu()` and `npc_cn20k_load_mkex_profile()`.
- Risks: many update paths span hardware programming plus multiple software maps; several error paths admit partial rollback only, and defrag explicitly treats some failures as non-recoverable. `npc_priv` is static/global, so lifetime and multi-device assumptions matter. Lock ordering is subtle (`mcam->lock`, per-subbank locks, `npc_priv.lock`), and correctness depends on consistent MCAM key-type/subbank geometry.
- Study notes: the core mental model is “two physical banks, multiple logical subbanks, X2/X4 key-width sections, optional virtual indices for movable entries.” Read in this order: MCAM entry read/write helpers, subbank alloc/free path, vidx maps, then defrag/default-rule code.
