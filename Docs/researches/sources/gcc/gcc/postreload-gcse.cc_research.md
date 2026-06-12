# Research: sources/gcc/gcc/postreload-gcse.cc

## Purpose
`postreload-gcse.cc` implements the `gcse2` RTL pass: a post-register-allocation, post-reload cleanup pass focused on eliminating fully or partially redundant loads, especially those introduced by spill/reload activity and later low-level optimizations.

## Important APIs/data structures
- Statistics accumulator `stats` tracks `moves_inserted`, `copies_inserted`, and `insns_deleted`.
- Expression tracking:
  - `expr` holds the canonical memory expression, cached hash, bitmap index, and list of available occurrences.
  - `expr_hasher` defines hash-table behavior.
  - `occr` records one available occurrence per basic block.
  - `unoccr` records predecessor-specific transformation work items.
- Dataflow support:
  - `reg_avail_info` records last-setting CUID per hard register.
  - `modifies_mem_list`, `modify_mem_list`, and `canon_modify_mem_list` track memory clobbers.
  - `transp` stores per-block transparency bitmaps.
  - `uid_cuid` maps RTL insn UIDs to monotonic per-function CUIDs.
- Main functions:
  - `alloc_mem`, `free_mem`
  - `compute_hash_table`
  - `eliminate_partially_redundant_load`
  - `eliminate_partially_redundant_loads`
  - `delete_redundant_insns`
  - `gcse_after_reload_main`
  - pass wrapper `pass_gcse2`

## Control flow
- `alloc_mem` initializes per-pass tables, obstacks, UID-to-CUID numbering, bitmap state, and expression hash-table storage.
- `compute_hash_table` processes each basic block twice:
  - first pass records register and memory modifications with `record_opr_changes`,
  - second pass calls `hash_scan_set` to insert only load/store expressions that remain available at block end.
- `hash_scan_set` restricts candidates aggressively to simple postreload loads/stores whose operands stay unchanged and whose memory/register behavior is safe.
- `eliminate_partially_redundant_loads` scans non-entry blocks, skips cold or structurally problematic blocks, and looks for load instructions that match an available expression.
- `eliminate_partially_redundant_load` then decides profitability and legality per predecessor:
  - finds matching available occurrences,
  - checks whether a move from an available register can replace the load,
  - estimates counts on available vs unavailable predecessors,
  - avoids unprofitable critical-edge splitting when profile information is weak,
  - inserts moves or cloned loads on edges,
  - deletes or marks the original load for later deletion.
- `delete_redundant_insns` performs deferred deletions from occurrence lists.
- `gcse_after_reload_main` ties everything together:
  - initializes alias analysis,
  - builds the expression table,
  - optionally computes transparency with `compute_transp`,
  - runs PRE-like load elimination,
  - commits edge insertions,
  - emits dump/statistics data,
  - tears down alias analysis and pass memory.
- `pass_gcse2::gate` enables the pass only when optimization is on, `flag_gcse_after_reload` is set, and the function is optimized for speed.

## Dependencies
- Depends on GCC RTL and CFG infrastructure via headers such as `rtl.h`, `cfgrtl.h`, `df.h`, `emit-rtl.h`, `recog.h`, `gcse-common.h`, `gcse.h`, and `tree-pass.h`.
- Relies on alias-analysis helpers (`init_alias_analysis`, `end_alias_analysis`), profile counts, and debug counters.
- Uses target/ABI hooks such as `targetm.cannot_modify_jumps_p()` and `insn_callee_abi(...)`.

## Integration points
- Integrates into the pass pipeline through `make_pass_gcse2` and `pass_data_gcse2`.
- Consumes CFG edges and may insert instructions on edges, so it interacts directly with later edge-commit and jump-label rebuild logic.
- Uses existing GCSE transparency computation (`compute_transp`) instead of defining a separate alias model.
- Emits dump output and statistics counters, so compiler reporting infrastructure can observe its effectiveness.

## Risks
- The pass is intentionally conservative but still works on postreload RTL, where legality is fragile. Register-stack targets, abnormal edges, tablejumps, and call clobbers are all explicit hazard areas.
- Profitability relies on profile data and tunable params such as `param_gcse_after_reload_partial_fraction` and `param_gcse_after_reload_critical_fraction`; bad tuning could grow code or split edges unprofitably.
- Expression tracking is local-plus-transparent rather than full global PRE, so precision depends heavily on alias analysis and the correctness of transparency bitmaps.
- Deferred deletion means transformed instructions may temporarily remain as discovery aids; ordering bugs here could cause use-after-delete style mistakes if invariants drift.
- The pass only handles simple loads/stores and intentionally ignores many harder RTL forms, so maintenance pressure may appear as missed optimization rather than obvious failure.

## Test/build signals
- The file has strong dump/debug signals: hash-table dumping, per-insn deletion logs, and end-of-pass stats.
- The pass records `statistics_counter_event` values for copies inserted, moves inserted, and deleted insns, which are useful runtime validation hooks.
- No standalone tests are embedded here; validation is by successful RTL compilation, stable CFG edge insertion, and optimization results under dump/profile builds.
