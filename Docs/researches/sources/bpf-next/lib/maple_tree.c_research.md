# Research: sources/bpf-next/lib/maple_tree.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/maple_tree.c`
- Purpose: core Maple Tree implementation for range-indexed storage in the kernel, including lookup, iteration, insertion, overwrite, erase, allocation-gap search, duplication, destruction, and debug validation/dump support.
- Important symbols/configuration: `ma_state` drives cursor/status (`ma_start`, `ma_active`, `ma_none`, `ma_root`, `ma_pause`, overflow/underflow/error); node typing is encoded in low bits via `mte_node_type()`, `mt_mk_node()`, `mte_mk_root()`; slot/pivot shape is table-driven by `mt_slots[]`, `mt_pivots[]`, `mt_min_slots[]`; `CONFIG_DEBUG_MAPLE_TREE` and `CONFIG_DEBUG_VM_MAPLE_TREE` enable stronger validation and unhashed pointer dumps.
- Dependencies: uses RCU (`rcu_dereference_*`, `call_rcu`, `kfree_rcu`), slab cache allocation (`maple_node_cache`, sheaf helpers), xarray internal-entry tagging (`xa_is_node`, `xa_is_internal`, `xa_is_zero`), lockdep/write-lock predicates, and tracepoints from `trace/events/maple_tree.h`.
- Integration role: this is the backing implementation behind exported Maple Tree APIs such as `mas_walk`, `mas_store`, `mas_store_gfp`, `mas_insert`, `mas_erase`, `mas_next/prev/find`, `mas_empty_area*`, `mtree_load/store/insert/erase`, `mtree_alloc_*`, `mtree_dup`, and tree teardown.
- Write-path structure: writes classify into `store_type` cases (`wr_exact_fit`, append, slot update, node rewrite, spanning store, split, rebalance, new/store root); preallocation is calculated up front (`mas_prealloc_calc`, `mas_wr_preallocate`) to support lock-safe retries and RCU-safe node replacement.
- Data-structure mechanics: pivots encode inclusive range ends; dense nodes imply pivots by index, range/arange nodes store pivots explicitly; allocation trees additionally maintain per-slot gap metadata and propagate max-gap updates upward.
- Lifetime/concurrency: dead nodes are self-parented (`mte_set_node_dead`) and guarded with memory barriers; readers must tolerate retries on dead nodes; full subtree replacement uses “topiary” cleanup lists plus deferred RCU free walking.
- Risks/study notes: very high complexity around parent-pointer bit packing, NULL-as-gap semantics, spanning writes, and metadata maintenance; correctness depends on subtle ordering and retry behavior. Best study path is `mas_start`/`mtree_range_walk` for reads, `mas_wr_store_type` + `mas_wr_store_entry` for writes, then duplication/destruction and `mt_validate` for invariants.
