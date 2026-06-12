# Research: sources/gcc/gcc/tree-ssa-dse.cc

## Purpose
`tree-ssa-dse.cc` implements GCC's GIMPLE SSA dead store elimination pass and related redundant zero-store cleanup. Its core job is to identify writes that are overwritten before any relevant read, optionally trim partially dead writes, and remove dead call/store side effects while preserving exception and CFG correctness.

## Important APIs/data structures
- `initialize_ao_ref_for_dse(gimple *, ao_ref *, bool)`: normalizes assignments, builtin mem* calls, `calloc`, and selected internal store builtins into alias-oracle memory references.
- `dse_classify_store(...) -> dse_store_status`: central classifier returning `DSE_STORE_LIVE`, `DSE_STORE_MAYBE_PARTIAL_DEAD`, or `DSE_STORE_DEAD`.
- `delete_dead_or_redundant_assignment(...)` and `delete_dead_or_redundant_call(...)`: remove dead statements, unlink virtual defs, release SSA defs, and queue EH/abnormal-edge cleanup.
- Byte tracking helpers: `setup_live_bytes_from_ref`, `clear_bytes_written_by`, `live_bytes_read`, `compute_trims`, `maybe_trim_partially_dead_store`, `maybe_trim_memstar_call`.
- Redundant zero-store helper: `dse_optimize_redundant_stores`.
- Mod/ref integration: `dse_optimize_call` uses `modref_summary`; optional `dse_stmt_to_dr_map` caches `data_reference` objects to refine alias checks.
- Pass object: `pass_dse`, configured by `pass_data_dse`, with optional `use_dr_analysis_p`.

## Control flow
- `pass_dse::execute` allocates cleanup bitmaps, optionally enables data-reference analysis, computes dominators, and walks basic blocks in reverse program order because DSE reasons from later kills back to earlier stores.
- For each statement with a virtual def, `dse_optimize_stmt` first rejects volatile/trapping cases that cannot be rewritten safely, then derives an `ao_ref`.
- Builtin `memcpy`/`memmove`/`memset`/`strncpy` families are handled specially: zero-length calls are dropped, redundant zero stores are removed, and partially dead calls may be trimmed at head/tail.
- General store classification calls `dse_classify_store`, which walks immediate virtual uses, looks through selected PHIs, stops on real reads, and treats downstream stores/clobbers as candidate killers. If byte tracking is enabled, it clears live-byte bits as later stores cover the original write.
- If all relevant bytes are killed, the statement is deleted or its call LHS is stripped; if only part is dead, trimming routines attempt to narrow constructors, complex stores, or mem* calls.
- After the reverse walk, the pass deletes trivially dead SSA defs and PHIs, purges dead EH/abnormal edges, frees optional DR-cache state, and returns `TODO_cleanup_cfg` when CFG cleanup is needed.

## Dependencies
- Heavy dependence on GIMPLE SSA infrastructure: `gimple`, iterators, SSA use-def walking, PHIs, `release_defs`, `update_stmt`, `unlink_stmt_vdef`.
- Alias and memory modeling: `ao_ref`, `alias.h`, `ref_maybe_used_by_stmt_p`, `stmt_kills_ref_p`, `ref_may_alias_global_p`.
- CFG/dominance utilities: `calculate_dominance_info`, `nearest_common_dominator`, DFS backedge marking, EH/abnormal-edge purge helpers.
- Interprocedural mod/ref: `ipa-modref.h`, `modref_summary`, `cgraph_node`.
- Loop/data-ref analysis for harder alias disambiguation and byte-tracking constraints.

## Integration points
- Public functionality is shared with other passes through `tree-ssa-dse.h`, especially `dse_classify_store` and assignment deletion helpers.
- The pass is gated by `flag_tree_dse` and requires `PROP_cfg | PROP_ssa`.
- It coordinates with GCC exception handling by deferring EH-edge cleanup via `need_eh_cleanup` and abnormal-call-edge cleanup via `need_ab_cleanup`.
- `dse_optimize_call` expands DSE beyond plain stores into removable calls when mod/ref summaries prove all writes dead.
- Optional DR analysis is enabled through `set_pass_param(0, bool)`, showing this pass can be instantiated in cheaper or more precise modes.

## Risks
- The algorithm relies on conservative alias reasoning; missed `ao_ref` initialization or uncertain alias results degrade optimization, while incorrect precision would be unsound.
- PHI/backedge handling is deliberately cautious around loops and irreducible regions; these cases are correctness-sensitive and can force stores to remain live.
- Partial-dead trimming only supports specific forms. Unsupported shapes stay live rather than risk malformed rewrites.
- Calls with EH, noreturn control effects, return slots, or global-memory interactions have extra guards; changing those guards carelessly could break CFG or ABI-sensitive semantics.
- Byte tracking is bounded by `param_dse_max_object_size` and query limits, so large objects or expensive alias chains may intentionally fall back to less aggressive behavior.

## Test/build signals
- Pass metadata declares a standard GIMPLE pass named `"dse"` with `TV_TREE_DSE` and required properties `PROP_cfg | PROP_ssa`.
- Runtime tuning knobs are visible in the source: `param_dse_max_alias_queries_per_store` and `param_dse_max_object_size`.
- Detailed dumps are supported throughout via `dump_file`/`TDF_DETAILS`, including deleted stores/calls and trim diagnostics, which are strong validation hooks for GCC tests.
- The pass sets `TODO_cleanup_cfg` when EH, abnormal, or PHI cleanup changes the CFG, and frees iteration-estimate data if SSA defs were released, indicating expected downstream rebuild work.
