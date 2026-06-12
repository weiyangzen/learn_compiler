# Chunk Research: chunk_1d22ced94c0f_0006

Source path: `sources/linux/tools/testing/radix-tree/maple.c`  
Line range: 33631-36517

## Scope

This chunk is the final section of the userspace Maple Tree test harness. It begins in the tail of `check_erase2_sets()` with 64-bit VM-capture erase/regression cases, then defines RCU stress tests, depth-first tree traversal comparison helpers, preallocation and spanning-write tests, duplication tests, miscellaneous farmer/regression test orchestration, and the weak userspace `main()`.

## APIs and Test Entry Points

- `rcu_reader_register(struct rcu_test_struct2 *test)` registers a userspace RCU thread, increments `test->thread_count`, and busy-waits until `test->start` is set.
- `rcu_reader_setup(struct rcu_reader_struct *reader, unsigned int id, struct rcu_test_struct2 *test)` initializes per-reader offsets for modify/delete/toggle/add/next cases across a 10-entry range group.
- `rcu_reader_fwd(void *ptr)` and `rcu_reader_rev(void *ptr)` are pthread reader bodies that iterate Maple Tree ranges forward and backward under `rcu_read_lock()`, validating index/last bounds and permitted old/new values during concurrent writer updates.
- `rcu_stress_fwd()` and `rcu_stress_rev()` are writer loops used by `rcu_stress()`. They repeatedly toggle one range, modify one range, delete one range, and add one previously removed range while readers are active.
- `rcu_stress(struct maple_tree *mt, bool forward)` constructs `RCU_RANGE_COUNT` random ranges, spawns alternating forward/reverse readers, removes the ranges intended to be added later, enables RCU mode, runs either the forward or reverse writer loop, joins readers, and validates the tree.
- `struct rcu_test_struct` plus `eval_rcu_entry()`, `rcu_val()`, `rcu_loop()`, `run_check_rcu()`, `run_check_rcu_slowread()`, and `run_check_rcu_slot_store()` implement a second RCU test family for point loads, advanced iterator loops, slow readers, and expanding slot-store behavior.
- `check_rcu_simulated()` performs single-threaded RCU interleavings with locked writer updates while a reader state is inside an RCU read-side critical section.
- `check_rcu_threaded()` sets up several RCU threaded scenarios, including spanning stores, expanding stores, forward/reverse stress, and slow reader checks.
- `mas_dfs_preorder()` and `check_dfs_preorder()` implement and validate a depth-first preorder traversal of Maple Tree nodes using internal `ma_state` navigation.
- `get_vacant_height()` computes the lowest non-leaf height with free space for a pending write, and `mas_allocated()` counts preallocated nodes in `mas->alloc` and `mas->sheaf`.
- `check_prealloc()` validates `mas_preallocate()`, `mas_wr_preallocate()`, `mas_store_prealloc()`, allocation failure behavior, node popping, and chained preallocations.
- `check_spanning_write()` exercises many spanning store and delete shapes, including sibling/cousin rebalances, full parent nodes, null-boundary expansion, multi-level cases, and 32-bit/64-bit shape differences.
- `check_null_expand()`, `check_nomem()`, `check_locky()`, `check_erase_rebalance()`, `check_mtree_dup()`, `check_spanning_store_height()`, `check_collapsing_rebalance()`, `check_nomem_writer_race()`, and `check_vma_modification()` are focused regression helpers for null coalescing, low-memory paths, locking/lockdep behavior, erase rebalance, tree duplication, height collapse, writer races, and VMA-like range modification.
- `farmer_tests()` is the main local orchestrator for this chunk's test helpers.
- `regression_tests()` currently calls `test_spanning_store_regression()`.
- `maple_tree_tests()` runs regression/farmer tests outside `BENCH`, then runs `maple_tree_seed()` and `maple_tree_harvest()`.
- `main()` initializes the maple tree shim, invokes tests, waits for RCU callbacks, prints leaked allocation count if any, and returns.

## Control Flow

- Lines 33631-33915 finish a long `#if defined(CONFIG_64BIT)` suite of captured VM erase cases. Each case resets or reinitializes `mt`, loads one of `set18` through `set43` via `check_erase2_testset()`, optionally runs a specific query such as `mas_empty_area_rev()`, `mas_find()`, `mas_prev()`, or `mtree_load()`, checks expected state with `MT_BUG_ON()`, validates, and destroys the tree.
- The RCU stress flow has a producer/consumer structure. `rcu_stress()` builds ranges and creates readers first, removes future-add ranges, enables RCU mode, waits briefly for readers, then calls a writer loop. Readers repeatedly scan their assigned 10-range window and tolerate exactly the value transitions scheduled by the writer loop.
- Forward RCU reader control is iterator-based with `mas_for_each()`. It adjusts expected slot index when a delete causes a jump to the flip slot or when an add has not appeared yet and iteration skips to the next slot.
- Reverse RCU reader control is manual with `mas_prev()`. It starts from the end of a 10-range group and decrements while accounting for the same delete/add transitions in reverse.
- `run_check_rcu()` and `run_check_rcu_slowread()` start many reader threads, perform one or many writer stores after a short yield, join readers, and assert that readers observed new values at least once.
- `check_rcu_simulated()` manually interleaves `mas_walk()`, `mas_next()`, and `mas_prev()` with locked stores to check that reader states under RCU see either the old or intended new slot after exact, partial, wider-than-entry, whole-node, and whole-tree overwrites.
- `mas_dfs_preorder()` is a state-machine traversal. From `ma_start` it calls `mas_start()`. Otherwise it descends through slots until a leaf or exhausted child range is reached, then ascends via parent slots until it can continue or reaches root, updating `mas->min` and `mas->max` from pivots before returning each visited node.
- `build_full_tree()` repeatedly finds the largest range in a subtree, splits it by storing over half the range, and continues until all nodes at the requested height are full or no further split is possible.
- `check_erase_rebalance()` builds a full tree, expands it to height 5, edits specific nodes into a known occupancy shape, then erases a range intended to trigger a formerly over-aggressive rebalance path.
- `check_mtree_dup()` exercises `mtree_dup()` across root-only, invalid argument, full-tree, normal-tree, and simulated allocation failure cases, using `compare_tree()` for structural equality.
- `farmer_tests()` sequences most of the test helpers on a reusable `DEFINE_MTREE(tree)`, generally using `mt_init_flags()`, calling a helper, and then destroying the tree.

## State and Data

- The tail of `check_erase2_sets()` depends on static test arrays `set18` through `set43` declared earlier in the same function/file. It also toggles simulated allocation behavior through `mt_set_non_kernel()`.
- `struct rcu_test_struct2` tracks the shared RCU stress tree, start/stop flags, reader count, observation counters, pause timing, per-range start/end arrays, and a dump mutex.
- `struct rcu_reader_struct` derives five offsets from each reader id: `mod`, `del`, `flip`, `add`, and `next`. These offsets define the expected concurrent mutation pattern for a 10-entry window.
- `struct rcu_test_struct` holds the second RCU suite's target tree, expected old/new entries, range bounds, sleep timings, observation counters, and a mutex to serialize error dumps.
- `MA_STATE` objects carry mutable traversal and write cursors. This chunk frequently mutates `mas.index`, `mas.last`, `mas.min`, `mas.max`, `mas.offset`, `mas.node`, `mas.status`, and allocation fields.
- Tree flags are part of the tested state. The chunk switches among plain flags, `MT_FLAGS_ALLOC_RANGE`, `MT_FLAGS_USE_RCU`, and `MT_FLAGS_LOCK_EXTERN`, and uses `mt_set_in_rcu()`/`mt_clear_in_rcu()` for RCU-mode behavior.
- Simulated memory pressure uses `mt_set_non_kernel()` and `GFP_NOWAIT`/`GFP_ATOMIC` paths to force or detect `-ENOMEM`.
- `compare_node()` intentionally masks pointer address bits out of parents and child slots before comparing copied `struct maple_node` contents, so the state comparison focuses on shape, type/tag bits, pivots, gaps, and metadata rather than allocation addresses.

## Dependencies

- Maple Tree public-style APIs used here include `mt_init_flags()`, `mtree_store()`, `mtree_store_range()`, `mtree_insert()`, `mtree_insert_range()`, `mtree_load()`, `mtree_destroy()`, `__mt_destroy()`, `mtree_dup()`, `mtree_empty()`, `mtree_lock()`, `mtree_unlock()`, `mt_validate()`, `mt_height()`, `mt_set_in_rcu()`, `mt_clear_in_rcu()`, and `mt_in_rcu()`.
- Advanced Maple state APIs include `mas_set()`, `mas_set_range()`, `__mas_set_range()`, `mas_reset()`, `mas_start()`, `mas_walk()`, `mas_for_each()`, `mas_next()`, `mas_prev()`, `mas_next_range()`, `mas_prev_range()`, `mas_next_sibling()`, `mas_ascend()`, `mas_descend()`, `mas_node_walk()`, `mas_store()`, `mas_store_gfp()`, `mas_store_prealloc()`, `mas_preallocate()`, `mas_wr_preallocate()`, `mas_nomem()`, `mas_destroy()`, `mas_erase()`, `mas_empty_area_rev()`, `mas_find()`, `mas_pop_node()`, and helpers such as `mas_data_end()`, `mas_mt_height()`, `mas_is_err()`, `mas_is_span_wr()`, and `mas_is_none()`.
- Internal node helpers include `mte_is_leaf()`, `mte_is_root()`, `mte_parent()`, `mte_parent_slot()`, `mte_node_type()`, `mte_to_node()`, `mas_get_slot()`, `ma_pivots()`, `ma_slots()`, `ma_is_leaf()`, `ma_is_root()`, `mas_safe_pivot()`, `mas_safe_min()`, `ma_parent_ptr()`, `ma_free_rcu()`, `mt_alloc_one()`, `mt_mk_node()`, `mas_mn()`, `mas_root()`, `xa_is_node()`, and `mt_slot_count()`.
- Test/assertion dependencies include `MT_BUG_ON()`, `MAS_BUG_ON()`, `BUG_ON()`, `check_load()`, `check_seq()`, `check_rev_seq()`, `mtree_test_store_range()`, `mtree_test_erase()`, `mt_dump()`, `mt_dump_dec`, and `mt_dump_hex`.
- Concurrency and userspace test dependencies include pthreads, `pthread_create()`, `pthread_join()`, `pthread_mutex_init()`, `pthread_mutex_trylock()`, `rcu_register_thread()`, `rcu_unregister_thread()`, `rcu_read_lock()`, `rcu_read_unlock()`, `rcu_barrier()`, `usleep()`, `uatomic_inc()`, `srand()`, `rand()`, and `time()`.
- Allocation and value dependencies include `GFP_KERNEL`, `GFP_NOWAIT`, `GFP_ATOMIC`, `ULONG_MAX`, `xa_mk_value()`, `MAPLE_32BIT`, `CONFIG_64BIT`, `MAPLE_NODE_MASK`, `MA_ROOT_PARENT`, `MA_ERROR()`, and `kmem_cache_sheaf_size()`.

## Risks and Edge Cases

- The chunk is heavily regression-oriented: many tests encode exact historical failure shapes in comments, such as missed gaps in reverse walking, infinite loops in `mas_prev()`, incorrect gap movement through empty nodes, off-by-one gap calculation, retry/rebalance parent pivot corruption, and deleting empty or end nodes.
- RCU tests rely on timing (`usleep(5)`, `usleep(test->pause)`) and observation counters. Slow or different schedulers may affect whether a reader observes a transient update, though the loops are long enough to make that likely.
- `rcu_stress()` appears to wait while `test.thread_count > ARRAY_SIZE(readers)`, which is unusual because the count starts at zero and readers increment it. This visible condition does not wait for all readers to register; if intentional, the brief sleep is the only startup delay.
- The reader validation code allows only specific old/new values for modified or toggled ranges. Any additional Maple Tree behavior that exposes intermediate nulls or partially coalesced ranges under RCU would trip hard assertions.
- `compare_node()` compares copied `struct maple_node` memory after masking pointer address bits. Any uninitialized padding or metadata not normalized by the copy/mask path could cause false structural mismatch.
- `build_full_tree()` can become expensive at higher heights and explicitly documents that height should not exceed 3 for normal duplication testing, although `check_erase_rebalance()` uses height 4 and then expands to height 5 for a targeted case.
- Many helpers assume lock state conventions. Some functions lock internally, while `check_collapsing_rebalance()` calls `mtree_unlock(mt)` without locking inside the visible function, implying the caller or preceding behavior must have established lock ownership or that this is relying on hidden Maple Tree state behavior.
- Several tests are architecture-gated or architecture-sensitive. Expected DFS node counts and boundary values differ for `MAPLE_32BIT`, while RCU simulated/threaded tests and VM-capture erase cases are skipped or included based on `CONFIG_64BIT`.
- Low-memory tests manipulate global/non-kernel allocation simulation with `mt_set_non_kernel()` and callback hooks with `mt_set_private()`/`mt_set_callback()`. Failure to reset those globals would contaminate later tests; this chunk mostly resets them, but cross-chunk initialization and cleanup semantics matter.
- `check_mtree_dup()` allocation-failure setup has a visible suspicious loop: `for (i = 0; i < 30; i += 3)` stores using `j`, not `i`, after prior loops. This may intentionally reuse the last `j`, but it is a maintenance risk and should be reviewed in whole-file context.
- `check_vma_modification()` calls `mt_dump(mt, mt_dump_hex)` during the simulated VMA modification path, producing output during `farmer_tests()` on 64-bit builds.

## Unresolved Cross-Chunk References

- The start of `check_erase2_sets()` and definitions of `set18` through `set43` are above this chunk. This chunk only shows their use and the regression assertions associated with those arrays.
- `struct rcu_test_struct2`, `struct rcu_test_struct3`, `struct rcu_reader_struct`, `RCU_RANGE_COUNT`, and `RCU_MT_BUG_ON()` are defined near the top of the file, outside this chunk.
- Core Maple Tree implementation and many internal helpers come from included files near the top of `maple.c`: `test.h`, `../shared/maple-shim.c`, and `../../../lib/test_maple_tree.c`.
- `check_erase2_testset()`, `check_erase_testset()`, `check_seq()`, `check_rev_seq()`, `check_load()`, and `mtree_test_store_range()` are defined earlier or in included helpers.
- `maple_tree_seed()` and `maple_tree_harvest()` are called by `maple_tree_tests()` but are defined outside this chunk.
- `test_kmem_cache_bulk()` is declared `extern` in this chunk and implemented elsewhere.
- The correctness of `mt_set_private()`, `mt_set_callback()`, and the callback-triggered race in `check_nomem_writer_race()` depends on allocation-failure/callback machinery outside this visible range.
- The weak `main()` assumes initialization and allocation accounting state from earlier code, especially `maple_tree_init()` and global `nr_allocated`.
