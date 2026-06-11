# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.h

Source group: `group-002539-7a5de4e13f98`
Grouped report: `Docs/researches/groups/group-002539-7a5de4e13f98_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.h`
- Purpose: internal header for flow-steering helpers and shared extraction-field macros.
- Important symbols/config: register-field masks `NPC_BYTESM`, `NPC_HDR_OFFSET`, `NPC_KEY_OFFSET`, `NPC_LDATA_EN`; helper exports `npc_update_entry()`, `npc_update_flow()`, and `npc_populate_mcam_mdata()`.
- Dependencies: expects `enum key_fields`, `struct flow_msg`, `struct mcam_entry_mdata`, CN20K entry types, and `struct rvu` from other headers.
- Integration role: isolates the common flow-to-entry transformation API used by both generic flow install code and hash/exact-match support.
- Risks: these macros encode hardware register layout locally, so drift from the actual register definitions would corrupt field discovery.
- Study notes: `mcam_entry_mdata` is the abstraction that lets one code path populate either legacy `mcam_entry` or CN20K `cn20k_mcam_entry`.
