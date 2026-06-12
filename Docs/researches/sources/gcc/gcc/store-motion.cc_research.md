# Research: sources/gcc/gcc/store-motion.cc

## Purpose
`store-motion.cc` implements GCC's RTL downward store motion pass. It identifies repeated movable stores to the same memory location, models them as dataflow expressions on the reverse CFG, deletes redundant earlier stores, and re-inserts stores on selected edges or block entries using reverse lazy code motion.

## Important APIs/Data Structures
- `st_expr` is the core tracked expression record. It stores the destination `MEM` pattern, referenced registers, anticipatable store list, available store list, a dataflow index, hash value, and the temporary register used when a store is moved.
- `store_motion_mems` and `store_motion_mems_table` hold the tracked store set as both a linked list and a hash table keyed by RTL expression equivalence.
- Local/global dataflow bitmaps are `st_kill`, `st_avloc`, `st_antloc`, `st_transp`, `st_insert_map`, and `st_delete_map`.
- Discovery and analysis helpers include `st_expr_entry`, `find_moveable_store`, `compute_store_table`, and `build_store_vectors`.
- Rewrite helpers include `replace_store_insn`, `delete_store`, `insert_store`, and `remove_reachable_equiv_notes`.
- Pass entry points are `one_store_motion_pass`, `execute_rtl_store_motion`, `pass_rtl_store_motion`, and `make_pass_rtl_store_motion`.

## Control Flow
- The pass starts in `execute_rtl_store_motion`, which deletes unreachable blocks, runs `df_analyze`, and invokes `one_store_motion_pass`.
- `one_store_motion_pass` initializes alias analysis, calls `compute_store_table` to find candidate stores, then builds local dataflow vectors and runs `pre_edge_rev_lcm` to compute insertion/deletion maps on the reverse CFG.
- `compute_store_table` scans each basic block twice conceptually: first to track register defs in the block, then to call `find_moveable_store` on each nondebug insn. Candidates are rejected for volatility, block mode, side effects, trapping behavior, EH notes, or inability to materialize the source in a register.
- After LCM, the pass deletes selected stores within blocks through `delete_store`/`replace_store_insn`, then inserts replacement stores on edges or block starts via `insert_store`. Insertions are skipped on abnormal or fake edges.
- Cleanup frees store tables and bitmaps, removes fake exit edges, ends alias analysis, and sets `flag_rerun_cse_after_global_opts` if the pass changed anything.

## Dependencies
- RTL and DF infrastructure: `rtl.h`, `rtl-iter.h`, `df.h`, `expr.h`, and `print-rtl.h`.
- CFG and dataflow placement algorithms: `cfgrtl.h`, `cfganal.h`, `lcm.h`, and `cfgcleanup.h`.
- Pass-manager and tuning controls: `tree-pass.h`, `dbgcnt.h`, `predict.h`, and global optimization flags.
- Alias analysis and edge insertion primitives from the surrounding RTL backend.

## Integration Points
- The pass is registered as an `RTL_PASS` named `"store_motion"` and constructed by `make_pass_rtl_store_motion`.
- `gate` ties execution to `optimize > 0`, `flag_gcse_sm`, no `setjmp`, speed optimization, and the `dbg_cnt(store_motion)` debug counter.
- It communicates with later passes by rewriting RTL, by invalidating `REG_EQUAL`/`REG_EQUIV` notes when memory equivalences become stale, and by requesting a rerun of CSE/global opts after transformations.

## Risks
- Correctness depends on conservative rejection of stores that may trap, alias badly, or carry exception-region metadata. A missed hazard would silently miscompile RTL.
- `remove_reachable_equiv_notes` is explicitly called out in the file TODOs as expensive and difficult to understand; note invalidation remains a maintenance risk.
- The pass can only move stores when value materialization into a register is legal, and its heuristics rely on alias analysis quality and reverse-LCM profitability.
- Abnormal edges and CFG peculiarities block optimization opportunities and complicate insertion placement logic.

## Test/Build Signals
- The file contains detailed `dump_file` traces for candidate lists, deletions, insertions, and summary statistics; these are the main debugging signals when the pass is enabled.
- The pass is off by policy on many targets and guarded by `flag_gcse_sm`, so meaningful validation comes from targeted bootstrap/tests with the pass enabled.
- Internal TODO comments about compile-time cost and data-structure choices signal known performance debt rather than build failures.
