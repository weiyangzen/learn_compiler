# Research: sources/bpf-next/tools/testing/radix-tree/maple.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/tools/testing/radix-tree/maple.c`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/tools/testing/radix-tree/maple.c/chunk-e2a23dae6da2-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/tools/testing/radix-tree/maple.c/chunk-e2a23dae6da2-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/tools/testing/radix-tree/maple.c/chunk-e2a23dae6da2-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/tools/testing/radix-tree/maple.c/chunk-e2a23dae6da2-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/tools/testing/radix-tree/maple.c/chunk-e2a23dae6da2-00005-of-00006_research.md` |
| 6 | 1310720-1386933 | `Docs/researches/chunks/sources/bpf-next/tools/testing/radix-tree/maple.c/chunk-e2a23dae6da2-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e2a23dae6da2-00001-of-00006`

## `sources/bpf-next/tools/testing/radix-tree/maple.c`

This chunk is userspace test code for Linux maple tree behavior, especially erase/range-store paths and RCU-sensitive cases. It adapts kernel test code into userspace by stubbing module macros and including `test.h`, `../shared/maple-shim.c`, and `../../../lib/test_maple_tree.c`.

Important symbols and configuration:
- `RCU_RANGE_COUNT`, `RCU_MT_BUG_ON`: RCU test sizing and a bug macro that also sets `test->stop`.
- `rcu_test_struct2`, `rcu_test_struct3`, `rcu_reader_struct`: shared state for threaded/RCU tests; only definitions are visible in this chunk.
- `check_erase()`: asserts `mtree_test_erase(mt, index)` returns the expected pointer.
- `check_erase_testset()`: deterministic erase/load/insert scenario using a fixed `set[]`; exercises RCU mode, non-kernel allocation behavior via `mt_set_non_kernel()`, node reuse, leaf/root behavior, coalescing, and tree shrinking.
- `STORE`, `SNULL`, `ERASE`: encoded operation types for generated crash reproducer sequences.
- `mas_ce2_over_count()`: estimates how many entries a range overwrite should remove, using maple-state iteration and start/end split cases.
- `mas_node_walk()`, `mas_descend_walk()`, `mas_tree_walk()`, `mas_range_load()`: local tree-walk helpers used by the erase2 tests to independently inspect range coverage rather than relying only on public lookup behavior.
- `check_erase2_testset()`: 64-bit-only test runner for generated operation arrays; applies store/null/erase operations, validates tree structure, compares counts using both `mt_for_each` and `mas_for_each`, and asserts index `0` remains empty.
- `check_erase2_sets()`: begins a large suite of VM/KVM-derived crash reproducer operation arrays (`set`, `set2`, ..., `set10` partially visible).

Dependencies are tightly coupled to kernel maple tree internals exposed through the shim: `struct maple_tree`, `struct ma_state`, `MA_STATE`, `mas_next`, `mas_start`, `mas_slot`, `mas_get_slot`, `mtree_load`, `mtree_test_erase`, `mtree_test_store_range`, `mt_validate`, `mt_for_each`, `mas_for_each`, RCU helpers, xarray value helpers, node type/pivot helpers, and maple entry/node state predicates.

Integration role: this file is not production maple tree logic; it is a userspace regression harness that pulls in kernel test and shim code to reproduce difficult internal states, especially allocation/reuse, coalescing, range overwrite accounting, iterator correctness, and RCU retry behavior. The operation arrays act as minimized or recorded crash reproducers.

Risks and sharp edges:
- The local walker duplicates internal maple traversal semantics; if core internals change, these helpers can become stale and either miss bugs or report false failures.
- `mas_ce2_over_count()` has complex split/count correction logic and an explicit retry cap; count expectations are fragile around zero entries, split ranges, and endpoint overlap.
- Many tests depend on allocation mode manipulation (`mt_set_non_kernel`) and root pointer identity, so allocator behavior is part of the tested surface.
- The chunk is partial: later definitions, actual invocation order, thread bodies, and complete `set10` contents are not visible here.

Study notes:
- Read `check_erase_testset()` first to understand the intended invariants: insert known keys, erase selected keys, validate holes, then stress coalescing and shrinking.
- Then study `mas_range_load()` and its helpers as the independent verification path used by `check_erase2_testset()`.
- The generated arrays should be treated as regression fixtures, not hand-authored examples; their value is in operation ordering and boundary coverage.

### Chunk 2: `chunk-e2a23dae6da2-00002-of-00006`

## `sources/bpf-next/tools/testing/radix-tree/maple.c`

This chunk is dominated by static test-vector data for maple tree range operations. It contains large `static const unsigned long setN[]` arrays, with operation triplets such as `STORE, start, end`, `ERASE, start, end`, and `SNULL, start, end`. The visible portion starts mid-array, then defines `set11` through `set23` at least partially.

Important symbols/configuration:
- `set11`-`set23`: ordered operation streams over unsigned-long index ranges.
- `STORE`: appears to insert or assign a range.
- `ERASE`: appears to remove a range.
- `SNULL`: appears to assert or set a null/empty range state; exact semantics are not visible here.
- `set12` includes comments marking contrived cases:
  - single-point store: `STORE, 140014592741375, 140014592741375`
  - “creates first entry retry”
- `set13` includes comments with apparent pointer-like values and one `deleted (257)` marker, suggesting replay of a captured kernel/maple-tree state.
- Later sets combine high virtual-address-like ranges, low numeric ranges such as `4194304`, and repeated widening/narrowing stores, likely stressing range splitting, merging, overwrite, null transitions, and erase behavior.

Dependencies are implicit. The chunk depends on macros or enum constants named `STORE`, `ERASE`, and `SNULL`, and on consumer code elsewhere in `maple.c` that interprets each array as command triples. Those definitions and consumers are not visible in this chunk.

Integration role: these arrays are fixture data for radix-tree/maple-tree testing under `tools/testing/radix-tree`. The visible data is not algorithmic implementation itself; it is replay input for exercising maple-tree range behavior across many edge cases, including adjacent ranges, single-page-sized intervals, large virtual-address ranges, repeated replacement of subranges, and erasure after splitting.

Risks and maintenance concerns:
- The arrays are manually fragile: every command must have exactly three entries, and a missing terminator or truncated range would silently corrupt later parsing if the consumer only walks by stride.
- The chunk begins and ends inside arrays, so correctness of surrounding braces, terminators, and invocation tables cannot be verified from this view.
- Large literal address values make intent hard to audit; comments are sparse except for a few special cases.
- Repeated overlapping stores and erases are likely intentional stress cases, so “deduplicating” or sorting this data would risk destroying test coverage.

Study notes:
- Treat each array as a chronological trace, not a set of final ranges.
- Focus on boundary behavior: exact endpoints, one-element erases, adjacent range splits, and repeated overwrite of the same start address.
- `SNULL` cases are especially important because they appear to force null gaps inside previously stored ranges, then restore or erase adjacent pieces.
- `set12`, `set13`, and the long `SNULL`-heavy `set14`-`set20` sequences are the most useful visible cases for understanding retry, deletion, splitting, and range-hole behavior.

### Chunk 3: `chunk-e2a23dae6da2-00003-of-00006`

## `sources/bpf-next/tools/testing/radix-tree/maple.c` (chunk `chunk-e2a23dae6da2-00003-of-00006`)

This chunk is almost entirely a serialized test corpus: large `static const unsigned long` arrays, ending one prior dataset and then defining `set24[]` and the start of `set25[]`. The data is opcode-driven rather than algorithmic in this view. Repeated tokens `STORE`, `SNULL`, and `ERASE` are interleaved with two large integer operands, so the visible structure is a flat instruction stream for a test harness to replay.

Important symbols visible here are `set24[]` and `set25[]`. Their contents show recurring patterns of:
- `STORE, start, end`
- `SNULL, start, end`
- `ERASE, start, end`

From the data shape alone, these appear to encode range-oriented operations over `unsigned long` keys/intervals, including split/recombine scenarios. The values span tiny constants like `4194304` and `7221248` as well as very large 64-bit-looking numbers, which suggests these datasets are meant to stress high-index, sparse, and irregular layouts. The repeated “split a range into left/right subranges, erase one side, then restorage” pattern is especially prominent.

Dependencies are implicit: these arrays require `STORE`, `SNULL`, and `ERASE` to be defined elsewhere as numeric opcodes or macros, and some other routine must consume each array in-order. This chunk does not show that executor, so the integration role visible here is “input fixture” for a broader maple/radix-tree test harness.

Risks and maintenance concerns:
- Strong dependence on `unsigned long` width. On 32-bit builds, many literals shown here would not fit naturally, so portability depends on surrounding code/build assumptions not visible in this chunk.
- Very low readability and auditability; correctness is effectively embedded in raw numbers.
- Large static tables can increase object size and make regressions hard to localize.
- Because operation semantics are external to this chunk, a bad opcode definition or parser bug would invalidate many cases at once.

Study notes:
- Treat this as generated or captured replay data, not hand-authored logic.
- The interesting question for follow-up is how the harness decodes these triplets and what invariants `SNULL` versus `STORE` are asserting.
- `set24[]` appears to exercise many nested split/erase/reinsert sequences; `set25[]` starts another similarly structured scenario set.

### Chunk 4: `chunk-e2a23dae6da2-00004-of-00006`

## `sources/bpf-next/tools/testing/radix-tree/maple.c`

**Purpose:** This chunk is almost entirely static test-vector data for `maple.c`. It defines large `static const unsigned long` arrays containing operation streams over inclusive numeric ranges. The visible operation tokens are `STORE`, `ERASE`, and `SNULL`, each followed by two unsigned long bounds. The file appears to use these arrays as replay inputs for maple/radix-tree range behavior tests.

**Important symbols/configuration:**
- Visible arrays include the tail of a previous set, then `set26`, `set27`, `set28`, `set29`, `set30`, `set31`, `set32`, `set33`, and the beginning of `set34`.
- Each array stores triplets: operation token, start index/address, end index/address.
- `STORE` dominates the sequences and appears to insert or cover ranges.
- `ERASE` removes previously stored ranges or subranges.
- `SNULL` marks a distinct operation/checkpoint involving a range; its exact semantics are not defined in this chunk.
- Constants are large `unsigned long` values, many resembling canonical userspace virtual addresses plus some low addresses such as `4194304`, `33853440`, and similar.

**Dependencies:** The chunk depends on definitions for `STORE`, `ERASE`, and `SNULL`, plus whatever replay harness consumes these `unsigned long` arrays. No includes, functions, structs, macros, or build configuration are visible here. Because the arrays use large values, the tests implicitly depend on `unsigned long` being wide enough for the supplied ranges.

**Integration role:** These arrays are likely fixtures for a data-driven test runner elsewhere in `maple.c`. The operation streams exercise repeated range splitting, merging, overwriting, null-handling, and erasure across many address-like intervals. Later sets, especially `set29` through `set34`, contain broad hierarchical range subdivision patterns followed by many erase operations, making them useful for stressing tree rebalancing and boundary handling.

**Risks:**
- The visible chunk starts and ends inside array data, so the surrounding declarations, dispatch table, and validation logic are unavailable.
- The format is fragile: a missing comma, terminator, or operation token would corrupt all subsequent triplet parsing.
- The very large constants may fail or truncate on 32-bit `unsigned long` platforms.
- The arrays look generated or captured; manual review for semantic correctness is difficult.
- Repeated adjacent ranges such as `x..x+4095`, `x+4096..y`, and erase/re-store loops make off-by-one bugs especially important.

**Study notes:**
- Treat each set as a replay script, not algorithmic code.
- Pay attention to inclusive range boundaries: many operations split exactly at `4095`, `8191`, `16383`, `32767`, or larger power-of-two aligned offsets.
- The dense erase blocks in `set29` through `set32` are likely the highest-value parts for studying deletion behavior.
- `set34` is truncated in this chunk, so do not assume its initializer or operation sequence is complete from this view alone.

### Chunk 5: `chunk-e2a23dae6da2-00005-of-00006`

## `sources/bpf-next/tools/testing/radix-tree/maple.c`

This chunk is a partial view of a Maple Tree regression test. Most of it is static operation data: arrays `set35` through `set43`, plus the tail of a previous set. Each array encodes a sequence of range operations using visible tokens `STORE`, `SNULL`, and `ERASE`, followed by start/end unsigned long bounds. The ranges include high user-space-like addresses, 32-bit address ranges, dense adjacent ranges, repeated inserts/nulls, and erase-heavy cleanup sequences.

Important visible symbols and configuration:

- `static const unsigned long set35[]` ... `set43[]`: scripted test traces consumed by `check_erase2_testset()`.
- `STORE`, `SNULL`, `ERASE`: operation markers embedded in the unsigned long arrays.
- `MA_STATE(mas, mt, 0, 0)`: initializes a Maple Tree iterator/state object for tree `mt`.
- `mt_init_flags(mt, 0)` and `mt_init_flags(mt, MT_FLAGS_ALLOC_RANGE)`: reset the tree under normal and allocation-range modes.
- `mt_set_non_kernel(...)`: toggles non-kernel address handling with values such as `2`, `3`, `99`, and `100`.
- `check_erase2_testset(mt, setN, ARRAY_SIZE(setN))`: main replay/assertion helper for each operation trace.
- `mas_empty_area_rev(&mas, min, max, size)`: reverse empty-area search; visible assertions check `mas.last`.
- `mt_find()`, `mtree_erase()`, `mtree_destroy()`: direct tree query, deletion, and teardown operations.
- `rcu_read_lock()`, `rcu_read_unlock()`, `rcu_barrier()`: test-side synchronization around Maple Tree iteration/destruction.
- `mas_for_each(&mas, entry, ULONG_MAX)`: full-tree iteration; skips `xa_is_zero(entry)`.
- `MT_BUG_ON()` and `BUG_ON()`: assertion mechanisms used to fail the test.

Dependencies visible from use are the Maple Tree API, XArray zero-entry representation, RCU primitives, kernel-style assertion macros, and array sizing helpers. Their definitions are not in this chunk, so exact behavior is not visible here.

Integration role: this code replays saved pathological address-map traces against Maple Tree erase, store, nulling, iteration, lookup, and reverse-gap-search behavior. The comments identify specific regressions: `set16` targets “limit updating at slot 0”; `set17` targets backwards walking and trailing null accounting; `set42` includes an `mmap: unmapped_area_topdown` diagnostic where a gap calculation around `4041162752` was previously suspect.

Risks and maintenance notes:

- The arrays are opaque fixture data; accidental edits to a single bound or operation token can invalidate a regression case without obvious compile-time failure.
- Many ranges exceed 32-bit values, so behavior depends on `unsigned long` width and target test configuration.
- Repeated `SNULL`/`STORE` patterns appear intentional for edge cases, not dead duplication.
- The visible chunk ends mid-statement at `mt_set_non_kernel(0`, so cleanup/assertions after `set17` cannot be verified from this view.
- `ptr` is initialized but not used in the visible chunk; it may be used outside the chunk.

Study notes: read the operation arrays as replay logs rather than hand-written algorithms. The executable logic is the short harness after `set43`: initialize tree mode, replay one trace, optionally run targeted lookup/iteration/gap-search assertions, synchronize RCU, destroy tree, then repeat with the next trace.

### Chunk 6: `chunk-e2a23dae6da2-00006-of-00006`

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
