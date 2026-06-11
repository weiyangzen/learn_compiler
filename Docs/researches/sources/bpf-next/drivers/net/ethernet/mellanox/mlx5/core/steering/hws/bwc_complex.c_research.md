# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.c`
- Purpose: splits oversized match masks across up to four chained submatchers, builds isolated tables for later submatchers, deduplicates identical subrules, and implements complex-rule move/destroy logic.
- Mask splitting: `hws_bwc_matcher_split_mask()` repeatedly extracts maximal single-definer subsets using `hws_get_simple_params()`. It auto-injects `metadata_reg_c_6` matches for all but the first submatcher and avoids ambiguous IPv6 lower-dword splits.
- Submatcher topology: first submatcher lives in the original table; later submatchers live in isolated tables created by `hws_isolated_table_create()`, reached through destination-table actions. Non-final submatchers use a fixed chain action list: set REG_C_6, jump to next table, then last action.
- Shared-subrule optimization: `rules_hash` keyed by computed match tag and `chain_ida` let multiple complex rules share one physical subrule per submatcher. `mlx5hws_bwc_complex_subrule_data` holds refcount, chain id, RTCs, and move bookkeeping.
- Rule creation/destruction: `mlx5hws_bwc_rule_create_complex()` clones user match params into a full `fte_match_param`, programs the first subrule, then programs later subrules while patching C6 with the previous chain id. Destroy decrements shared-subrule refs and skips HW delete for non-last sharers.
- Rehash integration: `mlx5hws_bwc_matcher_complex_move()` moves each unique physical subrule once and reuses the resulting RTC ids for duplicates; `mlx5hws_bwc_matcher_complex_move_first()` additionally updates isolated matchers’ end-FT links before moving rules to avoid loops.
- Dependencies/integration: relies on BWC simple matcher APIs, match-template/definer tag generation, rhashtable, ida, isolated tables, destination-table actions, modify-header action creation, and matcher end-ft update helpers.
- Risks: correctness depends on register C6 chain semantics and tag equality being a sufficient proxy for sharing. The splitting algorithm is greedy, not optimal; comments note it may create extra submatchers by refusing byte-granularity squeezing. Concurrent subrule refcount/hash handling is protected only by per-submatcher `hash_lock`.
- Study notes: this file explains why complex matching exists at all. The best entry points are `hws_match_params_exceeds_definer()`, `hws_bwc_matcher_split_mask()`, and `mlx5hws_bwc_rule_create_complex()`.
