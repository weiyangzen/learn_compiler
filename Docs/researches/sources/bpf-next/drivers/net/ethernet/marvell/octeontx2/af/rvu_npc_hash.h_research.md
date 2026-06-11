# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.h

Source group: `group-002539-7a5de4e13f98`
Grouped report: `Docs/researches/groups/group-002539-7a5de4e13f98_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.h`
- Purpose: shared definitions for hash extraction and exact-match support.
- Important symbols/config: secret keys (`RVU_NPC_HASH_SECRET_KEY*`), hash config macros (`KEX_LD_CFG_USE_HASH`, `KEX_LD_CFG_HASH`, `SET/GET_KEX_LD_HASH*`), `struct npc_mcam_kex_hash`, default profile `npc_mkex_hash_default`, exact-table enums/structs (`npc_exact_opc_type`, `npc_exact_table_entry`, `npc_exact_table`), and exported exact-match APIs.
- Dependencies: tied to NPC register macros and AF-owned structs from the rest of the driver.
- Integration role: central declaration point for both the programmable hash-extraction profile and the software bookkeeping around exact-match entries.
- Risks: duplicate declaration of `rvu_npc_exact_reset()` is present; comments indicate some fields are valid only in certain modes, so callers must respect those contracts; the fixed drop-rule capacity (`NPC_MCAM_DROP_RULE_MAX 30`) is a hard architectural limit in this layer.
- Study notes: the default hash profile defines two IPv6 hash slots for RX and TX, but they start disabled and are enabled dynamically based on actual KEX extraction width.
