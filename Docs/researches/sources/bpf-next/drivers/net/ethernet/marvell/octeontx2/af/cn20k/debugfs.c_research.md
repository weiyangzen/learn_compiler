# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.c

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/cn20k/debugfs.c`
- Purpose: CN20K debugfs helpers for inspecting NPC MCAM/subbank layout and pretty-printing CN20K NIX/NPA hardware contexts.
- Important symbols/flow: `npc_mcam_layout_show`, `npc_mcam_default_show`, `npc_vidx2idx_map_show`, `npc_idx2vidx_map_show`, `npc_defrag_show`; `npc_cn20k_debugfs_init/deinit`; context dump helpers `print_nix_cn20k_sq_ctx`, `print_nix_cn20k_cq_ctx`, `print_npa_cn20k_aura_ctx`, `print_npa_cn20k_pool_ctx`.
- Dependencies/integration/risk: uses `seq_file`, `debugfs`, `xarray`, NPC-private structs from `struct.h`/`cn20k/npc.h`, and `rvu->rvu_dbg.npc` as the parent directory. Risks are mostly observability-side: large dumps, lock ordering sensitivity, and debug-only exposure of internal indices/state.
