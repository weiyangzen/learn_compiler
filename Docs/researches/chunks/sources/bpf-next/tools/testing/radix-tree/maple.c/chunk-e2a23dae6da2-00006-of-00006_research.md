## `sources/bpf-next/tools/testing/radix-tree/maple.c` (chunk)

This chunk is the back half of the Maple Tree userspace self-test binary. It finishes a large captured-regression suite (`set18`-`set43`), then defines most of the stress and structural tests that validate traversal, rebalance, duplication, RCU visibility, preallocation, spanning writes, NULL expansion, and ENOMEM behavior before wiring everything into `farmer_tests()`, `maple_tree_tests()`, and a weak `main()`.

Important symbols and configuration:
- `check_erase2_sets()` tail: replays recorded VM failures against `mas_empty_area_rev()`, `mas_find()`, `mas_prev()`, `mtree_load()`, and `mt_validate()`. The comments document concrete historical bugs: bad reverse gap bounds, wrong parent pivot updates after rebalance, empty-node gap handling, and off-by-one gap math.
- RCU stress path: `rcu_reader_register()`, `rcu_reader_setup()`, `rcu_reader_fwd()`, `rcu_reader_rev()`, `rcu_stress_fwd()`, `rcu_stress_rev()`, `rcu_stress()`, `run_check_rcu()`, `run_check_rcu_slot_store()`, `run_check_rcu_slowread()`, `check_rcu_simulated()`, `check_rcu_threaded()`. These verify that readers under `mt_set_in_rcu()` see either old or new logical values while writers mutate, delete, re-add, toggle, or expand ranges.
- Structural helpers: `mas_dfs_preorder()` implements manual preorder DFS over internal nodes; `check_dfs_preorder()` asserts exact node visit counts for known trees. `compare_node()` and `compare_tree()` compare full tree shape while masking pointer-address differences.
- Tree-shape builders and write-path tests: `build_full_tree()`, `get_vacant_height()`, `mas_allocated()`, `check_prealloc()`, `check_spanning_write()`, `check_spanning_store_height()`, `check_collapsing_rebalance()`, `check_null_expand()`, `check_erase_rebalance()`, `check_mtree_dup()`, `test_spanning_store_regression()`.
- Fault-injection and lock/RCU edge cases: `check_nomem()`, `check_nomem_writer_race()`, `check_locky()`, `check_vma_modification()`.
- Compile/runtime gates visible here: `CONFIG_64BIT`, `MAPLE_32BIT`, `MT_FLAGS_ALLOC_RANGE`, `MT_FLAGS_LOCK_EXTERN`, `MT_FLAGS_USE_RCU`, `GFP_KERNEL`, `GFP_NOWAIT`, `GFP_ATOMIC`, plus `mt_set_non_kernel()` for allocation-failure simulation.

Dependencies visible in the chunk:
- Maple Tree internals and advanced-state APIs: `MA_STATE`, `MA_WR_STATE`, `mas_*`, `mtree_*`, `mt_validate()`, `mt_dump()`, `mt_height()`, `mt_slots[]`, `mte_*`, `ma_*`.
- Userspace RCU/threading test infrastructure: `rcu_register_thread()`, `rcu_read_lock()`, `rcu_barrier()`, `pthread_create()`, `pthread_join()`, `pthread_mutex_*()`, `uatomic_inc()`, `usleep()`.
- XArray-style encoded values via `xa_mk_value()`.

Integration role:
- This code is not production Maple Tree logic; it is a high-coupling validation harness for `tools/testing/radix-tree`. It exercises ABI-sensitive internals such as node layout, pivots, parent tags, slot counts, and RCU reader semantics, so it guards implementation changes that might preserve API behavior but break structural invariants.

Risks and fragility:
- Many tests assert exact heights, allocation counts, slot counts, or visit counts, so internal branching-factor/layout changes will legitimately break them.
- The regression replays use hard-coded address ranges from historical failures; they are intentionally architecture-specific and heavily gated for 64-bit behavior.
- Threaded RCU tests rely on timing (`usleep`) and loose start/stop coordination, which makes them sensitive to scheduler variance and potential flakiness outside the expected harness.
- Several tests directly manipulate internal state (`mas.node`, `mas.offset`, parent bits, callbacks, simulated alloc failures), so refactors to internals can invalidate tests even if public operations still work.

Study notes:
- The best entry points are `check_prealloc()` for allocation budgeting, `check_spanning_write()` for multi-node rebalance/collapse behavior, and `rcu_stress()` for reader/writer correctness under mutation.
- `build_full_tree()` plus `mas_dfs_preorder()` and `compare_tree()` form the structural-testing core: they create exact shapes, traverse them deterministically, and compare clones node-by-node.
- The RCU tests consistently encode the contract as “reader may see old or new value, but never malformed range metadata or torn updates,” which is the main concurrency invariant this chunk enforces.
