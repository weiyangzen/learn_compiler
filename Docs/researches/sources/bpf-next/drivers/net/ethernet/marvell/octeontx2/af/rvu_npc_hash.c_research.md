# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.c

Source group: `group-002539-7a5de4e13f98`
Grouped report: `Docs/researches/groups/group-002539-7a5de4e13f98_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.c`
- Purpose: two related subsystems. First, IPv6/hash extraction support for KEX fields using a Toeplitz-like hash. Second, exact-match table management for MAC filtering, including 4-way MEM table, CAM fallback, and per-port drop rules tied to MCAM.
- Important symbols/config: hash primitives (`rvu_npc_wide_extract`, `rvu_npc_lshift_key`, `rvu_npc_toeplitz_hash`, `npc_field_hash_calc`), KEX hash programming (`npc_program_mkex_hash`, `npc_update_field_hash`), exact-table alloc/free/update routines, promisc toggles, and `rvu_npc_exact_init()` which probes capability bits and installs drop-on-non-hit MCAM rules.
- Dependencies: uses `rvu_npc_fs` entry builders, secret-key/default-profile data from `rvu_npc_hash.h`, CGX/PF mapping, MCAM enable/write APIs, and exact-match related mailbox request types.
- Integration role: extends normal MCAM flow steering with compressed IPv6 matching and a separate exact-match database used for DMAC filtering and promisc gating.
- Risks: `rvu_npc_exact_add_table_entry()` deallocates the hardware table entry if drop-rule lookup fails after list insertion, but does not visibly remove the newly added software list/id state in that error path; `rvu_npc_exact_get_drop_rule_info()` returns the array slot `i` rather than the stored `drop_rule_idx`, which is only safe while both remain identical; many paths assume CGX-only exact-match support.
- Study notes: exact match is only enabled when `NPC_AF_CONST3` advertises it and RX KEX enables the exact-result nibble. The drop rule is the enforcement hook; exact entries only matter because they control whether that drop rule stays enabled.
