# Research: sources/bpf-next/drivers/ras/amd/atl/denormalize.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/denormalize.c`
- Purpose: reconstructs system physical address bit layout from a normalized address by reinserting channel/die/socket interleave bits and handling non-power-of-two DF4/DF4.5 cases.
- Important symbols: helpers to create bit gaps (`make_space_for_coh_st_id_*`), derive coherent-station IDs (`get_coh_st_id_df2/df4/mi300`, `calculate_coh_st_id`), and insert them (`insert_coh_st_id*`); complex DF4 NP2 and DF4.5 NP2 flows in `denorm_addr_df4_np2()` and `denorm_addr_df4p5_np2()`; final dispatcher `denormalize_address()`.
- Dependencies: relies on `df_cfg`, `addr_ctx.map`, `expand_bits/remove_bits` helpers, and other ATL helpers like `add_base_and_hole/remove_base_and_hole`. Several calculations also depend on logical-vs-physical coherent-station remapping arrays.
- Integration role: this is the most algorithmically dense ATL stage, bridging normalized UMC/CS-local addresses to pre-dehash system-address candidates.
- Risks: DF4.5 NP2 logic searches permutations of lost bits and dropped remainders, so correctness is subtle and performance depends on bounded search; many branches assume exact `intlv_mode` encodings; returning `~0ULL`/`-EINVAL` style errors requires careful caller handling.
- Study notes: separate “power-of-two/common” from “NP2/permutation search” paths. The comments around DF4.5 are unusually strong documentation and explain why brute-force validation against re-normalization is used.
